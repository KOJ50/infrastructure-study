# 레이어 관리

### 실습목표: 스크래치 이미지를 사용한 빌드

---

스크래치 이미지: 이미지를 빌드하기 위한 가장 최소한의 파일만 포함한 이미지

```
# 1. 실습 폴더 /build 이동 및 브랜치 변경
git switch 02-practice

# 2. 실습 폴더 /build/05.go-scratch 이동 및 브랜치 변경
cd 05.go-scratch

# 3. 이미지 빌드
docker build -t helloworld .

# 4. 컨테이너 실행
docker run -d -p 8080:8080 --name go-helloworld helloworld
```

- GO 언어를 사용하면 아무 것도 없는 스크래치 이미지에서 프로그램 실행 가능<br>
  => 프로그램을 정적 바이너리 파일로 빌드할 수 있다는 특징<br>
  => 이미지의 크기를 작게 구성하는데 정적 바이너리 파일로 빌드할 수 있도록 GO 언어 사용

---

# 캐싱을 활용한 빌드

---

![cache_front](cache_front.png)

#### Dockerfile 수정

![cache_front_dockerfile](cache_front_dockerfile.png)

=> 라이브러리 설치 부분을 분리해서 캐싱을 활용하면 라이브러리 정보가 변경되지 않을 경우 빌드할 때마다 시간 절약 가능

![cache_back_dockerfile](cache_back_dockerfile.png)

---

# 3Tier 아키텍처 구성

---

![proxy](proxy.png)

=> 웹 서버의 proxy 기능을 활용해서 웹 애플리케이션으로 클라이언트가 직접 접근하는 것을 막음<br>
=> 클라이언트는 오로지 웹 서버로만 요청 수행<br>
=> API 요청이 들어오면 웹 애플리케이션으로 프록시

![proxy_virtual_network](proxy_virtual_network.png)

1. 프론트엔드 컨테이너는 HOST OS의 80 포트로 접속
2. 백엔드 컨테이너는 Host OS의 80 포트의 /api 경로로 접근<br>
   => Nginx 서버에서 프록시되어 외부에서 접근 불가
3. 데이터베이스 컨테이너는 포트 포워딩이 없어 외부에서 접근 불가<br>
   => 내부 DNS 서버에 등록된 레코드를 통해 백엔드 컨테이너에서 leafy-postgres로 접속

---

# PostgreSQL 이중화 DB 구성

### 실습목표: Primary-Standby 방식으로 PostgreSQL 서버 이중화 구성

---

```
# 1. 테스트용 네트워크 생성
docker network create postgres

# 2. Primary 노드 실행
docker run -d \
  --name postgres-primary-0 \
  --network postgres \
  -v postgres_primary_data:/bitnami/postgresql \
  -e POSTGRESQL_POSTGRES_PASSWORD=adminpassword \
  -e POSTGRESQL_USERNAME=myuser \
  -e POSTGRESQL_PASSWORD=mypassword \
  -e POSTGRESQL_DATABASE=mydb \
  -e REPMGR_PASSWORD=repmgrpassword \
  -e REPMGR_PRIMARY_HOST=postgres-primary-0 \
  -e REPMGR_PRIMARY_PORT=5432 \
  -e REPMGR_PARTNER_NODES=postgres-primary-0,postgres-standby-1:5432 \
  -e REPMGR_NODE_NAME=postgres-primary-0 \
  -e REPMGR_NODE_NETWORK_NAME=postgres-primary-0 \
  -e REPMGR_PORT_NUMBER=5432 \
  devwikirepo/postgresql-repmgr:15

# 3. Standby 노드 실행
docker run -d \
  --name postgres-standby-1 \
  --network postgres \
  -v postgres_standby_data:/bitnami/postgresql \
  -e POSTGRESQL_POSTGRES_PASSWORD=adminpassword \
  -e POSTGRESQL_USERNAME=myuser \
  -e POSTGRESQL_PASSWORD=mypassword \
  -e POSTGRESQL_DATABASE=mydb \
  -e REPMGR_PASSWORD=repmgrpassword \
  -e REPMGR_PRIMARY_HOST=postgres-primary-0 \
  -e REPMGR_PRIMARY_PORT=5432 \
  -e REPMGR_PARTNER_NODES=postgres-primary-0,postgres-standby-1:5432 \
  -e REPMGR_NODE_NAME=postgres-standby-1 \
  -e REPMGR_NODE_NETWORK_NAME=postgres-standby-1 \
  -e REPMGR_PORT_NUMBER=5432 \
  devwikirepo/postgresql-repmgr:15

# 4. SHELL1, SHELL2에서 각 컨테이너의 로그 확인
docker logs -f postgres-primary-0
docker logs -f postgres-standby-1

# 5. Primary 노드에 테이블 생성 및 데이터 삽입
docker exec -it -e PGPASSWORD=mypassword postgres-primary-0 psql -U myuser -d mydb -c "CREATE TABLE sample (id SERIAL PRIMARY KEY, name VARCHAR(255));"
docker exec -it -e PGPASSWORD=mypassword postgres-primary-0 psql -U myuser -d mydb -c "INSERT INTO sample (name) VALUES ('John'), ('Jane'), ('Alice');"

# 6. Standby 노드에 데이터가 동기화되었는지 확인
docker exec -it -e PGPASSWORD=mypassword postgres-standby-1 psql -U myuser -d mydb -c "SELECT * FROM sample;"

```

### 컨테이너 확인

![check_container](check_container.png)

### 동기화 확인

![check_sync](check_sync.png)

---

# 컨테이너 애플리케이션 최적화

### 실습목표: docker stats 명령을 사용하여 컨테이너 리소스 사용량 조회

---

### 리소스 조회

```
docker run
--cpus={CPUcore수}
# 컨테이너가 사용할 최대 CPU 코어 수 정의
# (호스트 머신의 CPU 성능에 상대적)
# CPU 사용량 제한 가능

--memory={메모리용량}
# 컨테이너가 사용할 최대 메모리 정의
# (b, k, m, g 단위로 지정 가능)
# 메모리 사용량 제한 가능
```

- `docker stats (컨테이너명/ID)` : 실행 중인 컨테이너의 리소스 사용량 조회<br>
  (리소스 = CPU, 메모리, 네트워크 디스크)
- `docker events` : Host OS에서 발생하는 컨테이너 이벤트 로그 실시간 조회<br>
  => 컨테이너 생성, 종료 로그 조회

![docker_stats](docker_stats.png)

### 메모리 사용량 초과 시 상태 확인

![memory_over](memory_over.png)

---

# (Node.js, VS Code) 컨테이너 내부에서 개발환경 구성

### VS Code를 활용해서 Node.js 원격 개발환경 구성

---

![docker_container_json](docker_container_json.png)

- devcontainer.json : VS Code가 새로운 개발환경을 만들 때 사용하는 파일

|       필드명        |                                      역할                                       |
| :-----------------: | :-----------------------------------------------------------------------------: |
|       `name`        |                               개발환경 이름 지정                                |
|    `dockerfile`     |               개발환경을 구성하는데 필요한 Dockerfile의 이름 지정               |
|   `forwardPorts`    | `docker run` 명령의 `-p` 옵션과 동일 = 개발용 컨테이너 실행 시 지정한 포트 오픈 |
|  `customizations`   |                        VS Code의 확장팩 정보나 세팅 정보                        |
| `postCreateCommand` | 컨테이너가 생성된 다음 실행할 커맨드 입력 = Dockerfile의 CMD 커맨드와 역할 동일 |
|    `remoteUser`     |                     컨테이너 안에서 사용할 기본 사용자 지정                     |

![docker_container_json_architecture](docker_container_json_architecture.png)

---
