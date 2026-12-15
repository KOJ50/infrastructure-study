# 이미지와 컨테이너

### 실습목표: 여러 개의 컨테이너 실행 및 실행 중인 컨테이너 조회 및 삭제

---

![image_check](image_check.png)

`docker image ls` : 로컬 이미지 조회. 모든 이미지 조회<br>
`docker image ls (이미지명)` : 특정 이름을 가진 이미지만 조회

---

![container_delete](container_delete.png)

`docker -d run --name {컨테이너명} 이미지명` : 컨테이너 실행<br>
`-d`: 백그라운드 실행<br>
`--name {컨테이너명}`: 컨테이너의 이름 지정<br>
! 컨테이너 이름은 시스템 내에서 중복 불가능 !

`docker ps`: 실행 중인 컨테이너 리스트 조회<br>
`docker rm -f` : 실행 중인 컨테이너 삭제<br>
=> `docker rm` 으로는 실행 중인 컨테이너 삭제 불가능. 실행 중인 컨테이너 삭제를 위한 `-f` 옵션 부여

---

# 이미지의 메타데이터

### 실습목표: 이미지와 컨테이너 메타데이터 조회 및 env 덮어쓰기

---

![run_color](run_color.png)

`docker run -d 이미지명` : `-d`는 daemon의 약자로 컨테이너를 백그라운드에서 실행하도록 함

- `-d` 옵션 추가 시 = 지속적으로 실행되는 데몬 프로그램을 실행할 때 적합
- `-d` 옵션 제거 시 = 실행 후 종료되는 프로그램에 적합. 실시간으로 로그를 확인할 경우 등등

`docker image inspect 이미지명` : 이미지의 세부 정보 조회. 이미지의 메타데이터 확인
`docker container inspect 컨테이너명` : 컨테이너의 세부 정보 조회. 실행 중인 컨테이너 메타데이터 확인

---

`docker run 이미지명 (실행명령)` : 컨테이너 실행 시 메타데이터의 cmd 덮어쓰기
`docker run --env KEY=VALUE 이미지명` : 컨테이너 실행 시 메타데이터의 env 덮어쓰기

`cat 파일경로` : 파일의 내용을 출력하고 종료되는 일회성 명령어

![command_cat](command_cat.png)

1. cmd 덮어쓰기

- 기본 메타데이터로 실행 : `docker run -d --name defaultCmd nginx``
- 메타데이터 덮어쓰기 후 실행 : `docker run --name customCmd nginx cat usr/share/nginx/html/index.html`

![env](env.png)

2. env 덮어쓰기

- 기본 메타데이터로 실행 : `docker run -d --name defaultColorApp devwikirepo/envnodecolorapp`
- 메타데이터 ENV 추가 후 실행 : `docker run --name blueColorApp --env COLOR=blue devwikirepo/envnodecolorapp`

---

# 컨테이너의 라이프사이클

### 실습목표: 실행 중인 컨테이너의 로그 확인 및 상태 확인

---

`docker logs (컨테이너명)` : 컨테이너의 로그 조회. 실행 중인 컨테이너의 로그 확인 가능

`docker start -i (컨테이너명)` : 컨테이너를 실행 및 출력 연결
