# PostgreSQL 컨테이너 구성

---

![docker_cp](docker_cp.png)

`docker cp` 명령을 사용하면 실행 중인 컨테이너로 특정 파일을 복사 가능<br> + 컨테이너 내부에 있는 파일도 호스트 머신으로 복사 가능

- `docker cp 원본위치 복사될위치`: 컨테이너와 호스트 머신 간 파일 복사
- `docker cp 컨테이너명:원본위치 복사될위치`: 컨테이너 -> 호스트머신으로 파일 복사
- `docker cp 원본위치 컨테이너명:복사될위치`: 호스트머신 -> 컨테이너로 파일 복사

---

# Spring Boot 백엔드 컨테이너 구성

---

![docker_backend](docker_backend.png)

![docker_backend_gradle](docker_backend_gradle.png)

- gradle 실행 -> jar 파일 생성

---

# Vue.js 프론트엔드 컨테이너 구성

---

### 파일 복사

![docker_frontend_copy](docker_frontend_copy.png)

### 의존성 라이브러리 설치

![docker_frontend_install](docker_frontend_install.png)

### 프론트엔트 애플리케이션 빌드

![docker_frontend_build](docker_frontend_build.png)
