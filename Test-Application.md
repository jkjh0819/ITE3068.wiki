# 테스트 어플리케이션 소개
## 개발환경
 Python2, flask
필요한 모듈을 아래와 같이 설치할 수 있다.
```
pip install -r requirements.txt
```
<br>

## 실행방법

/testapp 폴더에서 아래와 같이 실행하면 `http://localhost:5000`으로 메인페이지에 접속할 수 있다.
```
python app.py
```
<br>

## Database api
#### mysql
`http://localhost:5000/mysql`과 같은 방식으로 Database의 1에서 `MAX_RANGE`까지의 레코드 중 무작위로 하나를 불러온다.

#### arcus
`http://localhost:5000/arcus`와 같은 방식으로 Database의 1에서 `MAX_RANGE`까지의 레코드 중 무작위로 하나를 아커스 캐시 클라우드에서 찾아본 뒤, hit가 나면 그 결과를 불러오고 그렇지 않으면 mysql 쿼리를 실행한다. 쿼리를 실행한 후에는 캐시 클라우드에 id를 key로, 레코드를 value로 저장한다.

#### nbase-arc
`http://localhost:5000/nbase`와 같은 방식으로 Database의 1에서 `MAX_RANGE`까지의 레코드 중 무작위로 하나를 nbase-arc 클러스터에서 찾아본 뒤, hit가 나면 그 결과를 불러오고 그렇지 않으면 `/arcus`와 마찬가지로 mysql 쿼리를 실행한다. 쿼리를 실행한 후에는 cluster에 id를 key로, 레코드를 value로 저장한다.
 nbase-arc를 사용할 때 기존 redis API를 그대로 사용할 수 있기 때문에 test application에서는 redis 모듈을 import 하였다.

#### init
`http://localhost:5000/init`로 실행합니다. nbase-arc가 키 해시 기반의 분산 저장 플랫폼이기 때문에 제대로된 성능을 내려면 미리 record를 가지고 있어야 합니다. 따라서 mysql DB에있는 30000개의 row를 먼저 redis 저장소에 저장합니다.  정상적으로 모든 데이터가 redis에 저장되면 IMPORT SUCCEED라는 메시지를 페이지에 출력합니다.

<br>

# 샘플 데이터 생성방법 소개
## Random generated data
table을 쉽게 생성하기 위해 pandas 라이브러리의 dataframe을 사용하였다.

[id, Username, Age, EmailAddress, CreatedAt] row를 가진 csv파일을 생성한다.

#### id
Auto-increment column  [Primary Key]


#### Username, EmailAddress
Username과 EmailAddress는 random으로 reasonable한 결과를 만들기 힘들어, [fakenamegenerator.com](http://www.fakenamegenerator.com)을 이용하였다.

#### Age
Age는 30을 mean으로 하고 5를 standard deviation으로 가지는 가우시안 분포이다. python의 random 모듈을 이용하였다.

```python
df = df.assign(Age=[int(random.gauss(30,5)) for x in range(df.shape[0])])
```

#### CreatedAt
CreatedAt은 인자로 기간을  받아 기간 내에서 무작위로 날짜와 시간을 생성한다.

gen_datetime 함수
```python
def gen_datetime(min_year=1900, max_year=datetime.now().year):
    # generate a datetime in format yyyy-mm-dd hh:mm:ss.000000
    start = datetime(min_year, 1, 1, 00, 00, 00)
    years = max_year - min_year + 1
    end = start + timedelta(days=365 * years)
    return start + (end - start) * random.random()
    
df = df.assign(CreatedAt=[gen_datetime(2010) for x in range(df.shape[0])])
```

<br>

## mysql DB에 load하기
 mysql 공식 이미지는 data를 volume에 저장하기 때문에, container와 같은 생명주기를 가진다. 그리고 이 volume은 `docker commit`을 통해 커밋이 되지 않는다. 따라서 mysql 이미지를 아래와 같은 Dockerfile을 이용하여 volume이 없이 생성했다. 이후 `row30000.csv`를 load하여 컨테이너를 커밋할 때 30000개의 row만큼의 데이터가 같이 커밋되는 것을 볼 수 있다.

Dockerfile
```docker
FROM mysql:latest 
RUN cp -r /var/lib/mysql /var/lib/mysql-no-volume
CMD ["--datadir", "/var/lib/mysql-no-volume"]
```

Build & run
```
docker build . -t [CONTAINER NAME]
docker run -e MYSQL_ROOT_PASSWORD=[ROOT PASSWORD] -it [CONTAINER NAME]
```
<br>
## query cache
mysql db는 기본적으로 쿼리 캐시를 지원한다. SELECT 명령문을 client에 보내는 결과와 함께 저장하는데, 이후 같은 SELECT 명령문이 들어올 경우에는, 이를 다시 실행하는 대신 쿼리 캐시에서 그 값을 뽑아낸다. 기본 docker mysql official image에서 쿼리 캐시는 1MB(1048576byte)이다. 따라서 캐싱을 하지 않는 결과를 뽑아내기 위해 superuser로 접속하여 아래의 문장을 실행하여 쿼리 캐시의 사이즈를 0으로 만들어 캐싱을 하지 못하게 하였다. 
```mysql
SET GLOBAL query_cache_size=0;
```
이후 다시 `query_cache_size`를 조회하면 이것이 0으로 바뀐 것을 볼 수 있다.

<br>

# Settings
`docker network create ite3068`를 쉘에 입력하여 도커 컨테이너 간의 네트워크 연결을 위한 네트워크를 생성한다.

그 다음 mysql, arcus, nbase-arc가 세팅되어 있는 이미지를 받아 컨테이너로 실행시키기 위해 `./start_app.sh` 를 실행한다. 해당 명령을 통해 mysql, arcus-admin, arcus-memcached-1/2/3, nbase-arc 컨테이너가 생성된다. 각각의 역할은 다음과 같다.

- mysql : 캐시 서버들이 붙을 기본 데이터 베이스, 이미 컨테이너 내에 데이터가 import되어 있다.
- arcus-admin : arcus-memcached 서버를 관리하는 컨테이너, /opt/arcus/scripts/conf안에 team6.json, team6-multi.json과 같은 configuration 파일이 존재하며, 이를 실행하는 방법은 [Arcus 파트](Arcus)에서 설명할 것이다.
- arcus-memcached-1/2/3 : arcus-memcached가 세팅되어 있는 컨테이너, 실행할 갯수를 결정하여 싱글노드/멀티노드를 결정할 수 있다.
- nbase-arc : nBase-ARC 서버가 세팅되어 있는 컨테이너

mysql, arcus-memcached-1, nbase-arc 에는 모니터링을 위한 hubblemon이 같이 설정되어 있다. 모니터링을 위한 hubblemon 실행은 [hubblemon 파트](Hubblemon)에서 설명할 것이다.

<br>

# Restart

컨테이너 삭제를 하려면 `./stop_app.sh` 를 실행하면 된다.

