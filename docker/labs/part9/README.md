# 도커 컴포즈(Docker Compose) 기본

### 실습목표: Docker Compose를 활용해 한 번에 필요한 환경 구성

---

- `docker compose up -d` : YAML 파일에 정의된 서비스 생성 및 시작<br>
  `-d` 옵션 : 실행하는 컨테이너를 백그라운드에서 실행하는 옵션
- `docker compose ps` : 현재 실행 중인 서비스 상태 표시
- `docker compose build` : 서비스를 실행하지 않고 현재 실행 중인 서비스의 이미지만 빌드
- `docker compose logs` : 실행 중인 서비스의 로그 한 번에 표시
- `docker compose down` : YAML 파일에 정의된 서비스 종료 및 제거
- `docker compose up -d --build` : 로컬에 동일한 이미지가 있어도 해당 이미지를 제거하고 다시 이미지를 빌드

![docker_compose_hitchecker_architecture](docker_compose_hitchecker_architecture.png)

- hitchecker는 접속 시도 횟수를 외부 캐시 저장소인 Redis에 저장
- hitchecker가 종료 또는 재생성 되어도 Redis에 접속 시도 횟수 저장
- docker compose를 사용해서 한 번에 hitchecker와 Redis 서버 구성

![docker_compose_log](docker_compose_log.png)

![docker_compose_code](docker_compose_log.png)

- hitchecker 컨테이너: 사용자가 개발한 애플리케이션이기 때문에 실행 시 빌드 필요<br>
  => PC에 hitchecker 1.0.0 이미지가 있으면 그대로 사용<br>
  => 없는 경우 build 경로의 Dockerfile 사용해 이미지 빌드
- redis: 외부의 이미지를 다운받아서 실행

### 공통 변수 활용

![common_variable](common_variable.png)

- 공통된 환경 변수를 한 곳에서 관리할 수 있기 때문에 가독성이 높아지고 변경에 강한 구조가 됨

---

# Leafy 도커 컴포즈(Docker Compose)

---

![leafy_docker_compose](leafy_docker_compose.png)

### 볼륨 추가

![leafy_docker_volume](leafy_docker_volume.png)

### 리소스 사용량 제한. 재시작 정책 지정

![leafy_docker_resource](leafy_docker_resource.png)

---
