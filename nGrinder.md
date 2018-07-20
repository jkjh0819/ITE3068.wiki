이 페이지는 script 실행 기반의 stress test tool로써 개발되고 있는 네이버 오픈소스프로젝트인 [nGrinder](http://naver.github.io/ngrinder/)와 관련된 소개와 테스트 어플리케이션에서 사용하고 있는 서버들의 성능을 측정한 과정 및 결과에 대한 설명을 담고 있습니다.

# Introduce
nGrinder는 Groovy, Jython등으로 작성된 test script를 실행시키고 결과를 받아와서 report를 도출해내는 tool로 stress test를 통한 성능측정을 도와준다. controller에 web app이 첨부되어 있어 편리하게 접근 가능하고, quick start를 통해 url 입력만으로 테스트 스크립트가 자동생성되며, 테스트를 진행할 때 필요한 요소들인 agent, virtual user 수 등을 직관적으로 설정 가능하게 되어있다. 

<br>

# Settings

- nGrinder의 설치는 [nGrinder installation guide](https://github.com/naver/ngrinder/wiki/Installation-Guide)에 따라서 진행하면 된다. 
- 설치가 된 이후에는 실행한 포트(이 프로젝트에서는 8080)로 접근하면 로그인 페이지가 뜨고, default id와 password인 admin/admin을 입력하여 접속한다. 
- 메인페이지에서는 url입력창에 테스트 어플리케이션이 실행되고 있는 url을 입력하면 자동으로 테스트 스크립트를 생성해주며, agent의 갯수, virtual user수, 테스트 실행시간을 결정할 수 있다. 
- 테스트 어플리케이션에 MAX_RANGE를 설정함으로써 테스트할 레코드의 개수를 조절할 수 있다.
- 테스트를 진행한 로컬 머신은 MacBook Air 1.7 GHz Intel Core i7, 8GB 1600MHz DDR3 이다.

<br>

# no cache server - MySQL
mysql 서버에 대한 성능 테스트는 http://<span></span>localhost/mysql 에 대해 진행한다. 3000개에 레코드에 대해
 랜덤으로 read operation을 수행하며, 성능측정 시간은 1분, virtual user수는 6으로 설정하여 테스트를 진행했다. 결과는 아래와 같다.
![mysql_3000_stress_test](https://hconnect.hanyang.ac.kr/SW_studio2_2017/team6/raw/61073e1939a297873ef92495ca616f7ed3248e6e/ngrinder_3000_with_hubblemon/ngrinder-mysql.png)

<br>

# Single cache server - Arcus
arcus cache server를 사용한 환경에 대한 성능 테스트는 http://<span></span>localhost/arcus 에서 진행한다. 3000개에 레코드에 대해  랜덤으로 read operation을 수행하며, 성능측정 시간은 1분, virtual user수는 6으로 설정하여 테스트를 진행했다. single cache server는 arcus-memcached-1만 사용하도록 설정한 상황일 때 진행했으며 결과는 아래와 같다.
![arcus_3000_stress_test_single](https://hconnect.hanyang.ac.kr/SW_studio2_2017/team6/raw/fdf94694c0577b1a661306d2b40d0d0805f6a2ac/ngrinder_3000_with_hubblemon/ngrinder-arcus-single.png)

<br>

# Multi cache server(Multinode) - Arcus
arcus cache server를 사용한 환경에 대한 성능 테스트는 http://<span></span>localhost/arcus 에서 진행한다. 3000개에 레코드에 대해 랜덤으로 read operation을 수행하며, 성능측정 시간은 1분, virtual user수는 6으로 설정하여 테스트를 진행했다. multi cache server는 arcus-memcached-1/2/3 모두 사용하도록 설정한 상황일 때 진행했으며 결과는 아래와 같다.
![arcus_3000_stress_test_multi](https://hconnect.hanyang.ac.kr/SW_studio2_2017/team6/raw/fdf94694c0577b1a661306d2b40d0d0805f6a2ac/ngrinder_3000_with_hubblemon/ngrinder-arcus-multi.png)

<br>

# nBase-ARC
nBase-ARC 서버에 대한 성능 테스트는 http://<span></span>localhost/arcus 에 대해 진행한다. 3000개에 레코드에 대해  랜덤으로 read operation을 수행하며, 성능측정 시간은 1분, virtual user수는 6으로 설정하여 테스트를 진행했다. 테스트에 사용한 nBase-ARC는 4개의 클러스터로 구성되어 있다. 결과는 아래와 같다.
![nbase_arc_3000_stress_test](https://hconnect.hanyang.ac.kr/SW_studio2_2017/team6/raw/742e679863959b202217c8d5c372aa880ac8ee0e/ngrinder_3000_with_hubblemon/ngrinder-nbase.png)

<br>

# Conclusion
- 일반 DBMS(MySQL)만 사용한 경우와 Arcus(single, multinode) 캐시서버를 붙여 사용한 경우의 결과를 TPS를 기준으로 분석해본 결과, 캐시서버를 사용한 결과가 확실히 좋게 나타났다. 1분동안 진행한 stress Test에서 도출된 MySQL 단독 환경의 TPS는 289이지만, Arcus 캐시서버가 같이 동작하는 경우의 TPS는 single 노드는 340.4, multi node는 324.3로 MySQL 단독 환경보다 빨라진 것을 알 수 있다.
- 캐시 서버를 사용하지 않는 경우 virtual user 수는 6개만 되어도 성능 측정이 힘들 정도로 로컬 머신이 느려진다. 그러나 캐시 서버를 사용하는 경우 virtual user 수가 50이 넘어도 감당할 수 있다. 캐시 서버를 사용하는 것이 트래픽 감소에 지대한 영향을 미치고, 이를 통해 수용할 수 있는 유저 수를 증가시킬 수 있음을 알 수 있다.
- Arcus single node와 multi node의 결과를 비교해보면 single node가 더 빠른 것을 알 수 있다. 테스트 레코드 갯수가 3000개로 단일 캐시서버의 용량을 다 채우지 못하기 때문에 multi node의 경우로 구성했을 때 증가하는 캐시 서버의 용량에 따라 탐색 속도가 느려지는 오버헤드가 더 커서 느려졌다고 추정할 수 있다. 테스트 레코드 수를 단일 캐시서버가 수용할 수 있는 레코드 수보다 크도록 증가시키면 multi node의 TPS가 single node의 TPS보다 좋아질 것으로 예측할 수 있다. 자주 접근되는 레코드를 캐시 서버에서 오래 가지고 있는다는 보장이 없기 때문이다. 그 부분을 보장해준다면 탐색속도의 오버헤드를 고려하였을 때 레코드 수를 늘려도 single node가 multi node보다  성능이 좋을 수 있다.
- nBase-ARC의 경우 MySQL 단독 사용, Arcus 캐시 서버 사용(single, multi node)보다 좋은 성능을 보인다. nBase-ARC는 키 해시 기반의 random partitioning을 사용하기 때문에 계산한 슬롯 번호를 통해 각 슬롯에 할당되어 있는 장비에 데이터를 저장한다. 따라서 접근이 MySQL 보다 빠르기 때문에 MySQL 단독 환경보다는 성능이 좋을 수 밖에 없다. 캐시서버를 사용하는 경우도 캐시의 히트 여부에 따라 오버헤드가 추가적으로 생길 수 있는 반면, nBase-ARC는 키 해시 기반 접근이므로 히트 여부를 신경쓸 필요 없이 접근이 가능하여 캐시서버를 사용한 경우보다 빠르게 된다.

