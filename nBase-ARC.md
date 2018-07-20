# n-base arc

### 소개
nBase-ARC는 네이버에서 사용하고 관리하고 있는 분산 저장 플랫폼으로 redis의 장점과 함께 Clustering을 구현한 저장소이다.

nBase-ARC는 전체 클러스터를 관리하는 configuration master와 복수의 클러스터로 구성되어 있다. 

하나의 클러스터는 여러 개의 게이트웨이(gateway)와 복제 그룹으로 이루어져 있고 각 복제 그룹의 단위 저장소가 Redis다.

nBase-ARC가 제공하는 가치로 네이버는 'nBase-ARC에서 제공하는 하나의 클러스터는 용량과 처리 속도에 제약이 없는 안전한 Redis DB'를 들고 있으며 redis API를 그대로 이용할 수 있다는 장점이 있다. 우리 프로젝트에서는 이런 이유로 test application에서 nBase-ARC 플랫폼에 접근하는데 redis-py 모듈을 사용하였다.

<br>

redis는 key-value store memory server로 빠른 처리 속도와 안정성을 자랑한다. 

nBase-ARC는 이 redis 서버 4개의 cluster로 이루어져 있다.
이는 `nbase-arc/tools/mgmt`에서 `fab main` 명령을 통해 확인할 수 있다.
![KakaoTalk_Photo_2017-12-15-20-29-30](/uploads/9d9badc21c656608b69ed528efe756ad/KakaoTalk_Photo_2017-12-15-20-29-30.png)

<br>

### 프로젝트 내 사용
`start_app.sh`에서 `docker run -d --net=ite3068 --name=nbase-arc -p 6000:6000 -p 4142:4142 jkjh0819/ite3068:nbase-hubble`을 통해 실행된다.

<br>

test app에서는 `nbase = redis.StrictRedis(port=6000)`를 통해 연결하였고, 
`http://localhost:5000/nbase`를 **하기 전** 먼저 `http://localhost:5000/init`을 통해 redis cluster에 Database의 row를 모두 insert하는 과정이 필요하다.

<br>

** nBase-ARC 플랫폼에 접속하기 전 `http://localhost:5000/init`을 먼저 접속해야 한다. **