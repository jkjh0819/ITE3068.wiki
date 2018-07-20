이 페이지는 Python3와 Django 기반의  monitoring tool로써 개발되고 있는네이버 오픈소스프로젝트인 [Hubblemon](https://github.com/naver/hubblemon)과 관련된 소개와 성능 측정 과정에서 진행한 모니터링 방법 및 결과에 대한 설명을 담고 있습니다.

<br>

# Introduce

Hubblemon은 처음에는 Arcus의 모니터링을 위해 시작되었으나, 현재는 redis, MySQL, Cubrid 등의 다른 클라이언트도 지원한다. 
Hubblemon의 실행을 위해서는 Hubblemon server, listener, client가 필요하며 모니터링 결과는 Django 기반의 web으로 확인할 수 있다.
Hubblemon server는 listener에 대한 정보를 client가 연결될 때 전달해주며, client는 모니터링할 서버에서 실행되어 수집한 정보를 listener에게 전달한다. listener는 전달 받은 정보를 저장한다. Web은 listener가 같은 장비(이 프로젝트에서는 도커를 사용하므로 컨테이너)에서 실행되고 있을 경우 자동으로 stat을 읽어오지만, 그렇지 않은 경우 원격에서 정보를 읽어와야 한다.

<br>

# Settings

`./start_app.sh` 에 실행되는 container 중 arcus-memcached-1, mysql, nbase-arc 도커 컨테이너에 이미 설정이 완료된 hubblemon 폴더가 존재한다. 각 설정은 arcus-hubblemon, mysql-hubblemon, nbase-hubblemon 폴더의 common/settings.py, collect_client/run_client.py에서 확인할 수 있다. mysql-hubblemon의 경우 추가적으로 client_,mysql_plugin.py가 수정되었다. 따라서 `docker exec -it DOCKER_CONTAINER_NAME /bin/bash`를 통해 도커 컨테이너의 /bin/bash를 실행 후 다음의 명령어를 실행하면 localhost에서 모니터링을 진행할 수 있다. 
```bash
cd hubblemon

python3 collect_server/run_server.py &
python3 collect_server/run_listener.py &
python3 collect_client/run_client.py &
python3 manage.py migrate

python3 manage.py runserver 0.0.0.0:4257   # mysql 컨테이너의 경우
python3 manage.py runserver 0.0.0.0:4120   # arcus 컨테이너의 경우
python3 manage.py runserver 0.0.0.0:4142   # nbase-arc 컨테이너의 경우
```
위의 명령어를 실행 후 로컬에서 localhost:4247 / 4120 / 4142 로 접속하면 해당 서버의 모니터링을 진행할 수 있다.
cloud와 instance는 마우스 커서를 칸에 click down하면 리스트가 표시되어 선택할 수 있게 되어있다.
nGrinder로 스트레스 테스트를 진행하면서 모니터링도 같이 진행하였다. 그 결과는 아래와 같으며, 분석 결과 또한 케이스 별로 나누어 설명할 것이다. 
아래 결과 화면 캡쳐 이후 컨테이너 설정이 업데이트 되어 실행시 화면에 약간 차이가 있을 수 있으나 실행방법은 동일하다. 

<br>

# MySQL Monitoring result
MySQL 단독 운영 환경에서 nGrinder 테스트를 진행하면서 확인한 모니터링 결과이다. 그래프 위 정보는 해당 그래프 시간 축에 커서를 올리면 확인이 가능했고, 결과 화면을 찍을 당시에는 커서를 화면 밖에 위치하여 그래프 위 정보가 뜨지 않았다. 첫 줄 가운데 그래프를 통해 들어온 query수의 변화를 확인할 수 있었고, 두 번째 줄 가장 오른쪽 그래프를 확인하면 db의 row에 대해 read 수를 알 수 있다. 테스트가 read에 대해 이루어지고 있었으므로 query수와 read수가 같은 것으로 보아 제대로 작동하고 있음을 알 수 있다.
![mysql_hubblemon_image](https://hconnect.hanyang.ac.kr/SW_studio2_2017/team6/raw/61073e1939a297873ef92495ca616f7ed3248e6e/ngrinder_3000_with_hubblemon/mysql-hubble1.png)
![mysql_hubblemon_image2](https://hconnect.hanyang.ac.kr/SW_studio2_2017/team6/raw/61073e1939a297873ef92495ca616f7ed3248e6e/ngrinder_3000_with_hubblemon/mysql-hubble2.png)

<br>

# Arcus Monitoring result
Arcus-single node 운영 환경에서 nGrinder 테스트를 진행하면서 확인한 모니터링 결과이다. 그래프 위 정보는 해당 그래프 시간 축에 커서를 올리면 확인이 가능했고, 결과 화면을 찍을 당시에는 커서를 화면 밖에 위치하여 그래프 위 정보가 뜨지 않았다. ruo91/arcus docker image 기반으로 실행을 했고 클라우드명을 수정하지 않았기 때문에 cloud 이름이 ruo91-cloud로 표기되었다. 첫 줄 가장 오른쪽 그래프를 확인하면 hit_ratio가 100임을 알 수 있다. 레코드 3000개에 대해 테스트를 진행하며 테스트 시작인 12시 26분 10초에서 1초가 채 지나기도 전에 hit_ratio가 100으로 올라갔다. 이를 통해 3000개 레코드는 단일 캐시서버에 다 올라갈 수 있음을 확인할 수 있었다.
![arcus_hubblemon_image](https://hconnect.hanyang.ac.kr/SW_studio2_2017/team6/raw/61073e1939a297873ef92495ca616f7ed3248e6e/ngrinder_3000_with_hubblemon/arcus-hubble.png)

<br>

# nBase-ARC Monitoring result
nBase-ARC 운영 환경에서 nGrinder 테스트를 진행하면서 확인한 모니터링 결과이다. 그래프 위 정보는 해당 그래프 시간 축에 커서를 올리면 확인이 가능했고, 결과 화면을 찍을 당시에는 커서를 화면 밖에 위치하여 그래프 위 정보가 뜨지 않았다. 4개의 클러스터로 되어 있어 instance목록에 4개의 instance가 뜬다. 첫 줄 가장 왼 쪽 그래프를 통해 테스트 시작 후에 memory_rss 값이 증가함을 볼 수 있다. memory_rss는 Resident Set Size(the number of memory pages consumed by the process)를 의미하며 test에서 query가 들어오면서 process가 이를 처리하기 위해 메모리를 할당받는 동작을 하는 것을 확인할 수 있는 결과이다. 
![nbase_arc_hubblemon_image](https://hconnect.hanyang.ac.kr/SW_studio2_2017/team6/raw/61073e1939a297873ef92495ca616f7ed3248e6e/ngrinder_3000_with_hubblemon/redis-hubble.png)