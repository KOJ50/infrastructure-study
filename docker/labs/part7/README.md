# 컨테이너의 상태(State)

### 실습목표: 컨테이너의 stateless 속성 확인

---

![container_stateless_run](container_stateless_run.png)

---

# 도커 볼륨(Volume)

### 실습목표: 도커 볼륨 생성 및 컨테이너 연결 확인

---

- `docker run -v {도커의 볼륨명}:{컨테이너의 내부 경로}`<br>
  => `-v` 옵션을 사용하면 볼륨을 컨테이너의 내부 경로로 마운트 가능<br>
  => `-v {도커의 볼륨 명}` : 도커 볼륨 이름<br>
  => `:{컨테이너의 내부 경로}` : 마운트할 컨테이너의 경로
- `docker run -v {도커 볼륨명1}:{컨테이너 내부 경로} -v {도커 볼륨명2}:{컨테이너 내부 경로}`<br>
  => `docker run -v volume1:/etc/postgresql -v volume2:/var/lib/postgresql/data`<br>
  => 하나의 컨테이너에 2개의 볼륨 사용 가능

- `docker volume ls` : 도커가 관리하는 볼륨 리스트 조회
- `docker volume inspect 볼륨명` : 해당 볼륨 상세 정보 조회
- `docker volume create 볼륨명` : 새로운 볼륨 생성
- `docker volume rm 볼륨명` : 볼륨 삭제<br>
  => 컨테이너에 마운트 되어 있는 볼륨 삭제 불가<br>
  => 해당 볼륨을 사용하는 컨테이너가 없을 때에만 볼륨 삭제 가능

### 데이터 저장 및 공유: PostgreSQL

- 실제 데이터베이스의 데이터가 volume1에 저장
- 컨테이너가 삭제되어도 데이터 영역은 남아 있음
- 새로운 컨테이너 생성 시 기존 데이터 영역 재활용 가능

![docker_volume_postgresql](docker_volume_postgresql.png)
