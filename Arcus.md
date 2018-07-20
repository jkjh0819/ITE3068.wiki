이 페이지는 memcached와 zookeeper를 기반으로 개발되고 있는 네이버 오픈소스프로젝트인 [Arcus](https://naver.github.io/arcus/)와 관련된 소개와 단일노드, 멀티노드의 구성 방법에 대한 설명을 담고 있습니다. 이번 프로젝트에서는 Arcus Python Client를 사용하였습니다.

<br>

# Arcus 소개
Arcus는 memcached와 zookeeper 기반으로 개발되고 있는 메모리 캐시 클라우드입니다.  memcached는 in-memory 위에서 동작하는 key-value 스토리지로  NoSQL 에 속하는 데이터 관리 솔루션 이며 key-value 데이터 모델을 기반으로 동작합니다. zookeeper는 분산된 시스템간의 정보 공유와 클러스터에 있는 서버들의 상태를 체크, 동기화를 위한 락(lock)을 처리하는 분산 코디네이션 서비스 시스템입니다. 따라서 
 Arcus는 memcached에 zookeeper를 이용하여 분산 캐시 시스템을 구현한 프로젝트라고 할 수 있습니다.

클라리언트로는 초기에 Java/C를 지원했고 현재 Python, C++, Ruby등 다른 언어들로도 지원해 나가고 있습니다. 

<br>

# 단일 노드 구성
Test application 페이지에서 설명했던 대로 `./start_app.sh`를 실행했을 경우 arcus-admin, arcus-memcached-1/2/3 컨테이너가 생성 및 실행되었을 것입니다.  단일 노드의 경우 arcus-memcached-1만 사용합니다.

`docker exec -it arcus-admin /bin/bash`를 통해 arcus-admin의 bash shell을 열고 다음의 명령어를 입력합니다.

```bash
cd /opt/arcus/scripts
sed -i 's/127.0.0.1:2181/172.20.0.3:2181/g' arcus.sh
sed -i 's/memcached -E/memcached -u memcached -E/g' arcus.sh
sed -i 's/memcached -E/memcached -u memcached -E/g' etc/arcus.sh
sed -i 's/memcached -E/memcached -u memcached -E/g' fabfile.py
# Password: memcached
scp /root/.ssh/authorized_keys root@172.20.0.3:/root/.ssh
./arcus.sh quicksetup conf/team6.json
```
만약 제대로 실행되지 않은 경우 arcus.sh의 zklist에 172.20.0.3 하나만 적혀있는지 확인 후 다시 실행하면 됩니다.

제대로 실행된 경우 Test Application에서 /arcus로 호출 시 같은 id에 대해서 cache miss 후 cache hit가 되는 모습을 확인 할 수 있습니다.

<br>

# 멀티 노드 구성
Test application 페이지에서 설명했던 대로 `./start_app.sh`를 실행했을 경우 arcus-admin, arcus-memcached-1/2/3 컨테이너가 생성 및 실행되었을 것입니다.  멀티 노드의 경우 arcus-memcached-1/2/3 모두를 사용합니다.

`docker exec -it arcus-admin /bin/bash`를 통해 arcus-admin의 bash shell을 열고 다음의 명령어를 입력합니다.

```bash
cd /opt/arcus/scripts
sed -i 's/127.0.0.1:2181/172.20.0.3:2181,172.20.0.4:2181,172.20.0.5:2181/g' arcus.sh
sed -i 's/memcached -E/memcached -u memcached -E/g' arcus.sh
sed -i 's/memcached -E/memcached -u memcached -E/g' etc/arcus.sh
sed -i 's/memcached -E/memcached -u memcached -E/g' fabfile.py
# Password: memcached
scp /root/.ssh/authorized_keys root@172.20.0.3:/root/.ssh
scp /root/.ssh/authorized_keys root@172.20.0.4:/root/.ssh
scp /root/.ssh/authorized_keys root@172.20.0.5:/root/.ssh
./arcus.sh quicksetup conf/team6-multi.json
```
만약 제대로 실행되지 않은 경우 arcus.sh의 zklist에 172.20.0.3, 172.20.0.4, 172.20.0.5 모두 적혀있는지 확인 후 다시 실행하면 됩니다.

제대로 실행된 경우 Test Application에서 /arcus로 호출 시 같은 id에 대해서 cache miss 후 cache hit가 되는 모습을 확인 할 수 있습니다.
