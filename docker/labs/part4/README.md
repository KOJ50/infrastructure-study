# 이미지와 레이어(Layer)

### 실습목표: 이미지들을 다운받고 이미지들의 레이어를 비교

---

`docker image history 이미지명`: 이미지의 레이어 이력 조회. 해당 이미지의 레이어가 어떻게 구성되어 있는지 확인 가능

![image_history](image_history.png)

### 복수의 컨테이너에 대해 Layer 확인

![check_layer](check_layer.png)

![multi_layer_check](multi_layer_check.png)

---

# 이미지 커밋(commit)

### 실습목표: Nginx를 실행하며 Shell로 접근하고 Shell 안에서 Nginx 이미지 수정 및 커밋을 사용해 새로운 이미지로 저장

---

![shell](shell.png)

![check_shell](check_shell.png)

`docker run -it --name 컨테이너명 이미지명 bin/bash`: 컨테이너 실행과 동시에 터미널 접속<br>
`-it` 옵션을 적으면 커맨드 창을 통해 실행할 컨테이너와 직접 상호작용 가능<br>
`bin/bash` : cmd의 shell을 명령어로 지정해야함

![change_detail](change_detail.png)

![commit](commit.png)

`docker commit -m 커밋명 실행중인컨테이너명 생성할이미지명`: 실행 중인 컨테이너를 이미지로 생성. 실행 중인 컨테이너의 상태를 새로운 이미지로 저장<br>
`-m` 옵션에 이미지에 저장할 커밋메세지 입력<br>
`실행중인컨테이너명 생성할이미지명` : 실행 중인 컨테이너 이름과 새롭게 만들 이미지 이름 저장

---

# 이미지 빌드(build)

### 실습목표: Dockerfile 생성 및 활용하여 컨테이너 생성

---

### 기본 Dockerfile 지시어

- `FROM 이미지명` : 새롭게 빌드할 이미지에 기반이 되는 베이스 이미지 지정
- `COPY 파일경로 복사할경로` : 원하는 파일을 레이어에 복사
- `CMD ["명령어"]` : 이미지를 컨테이너로 실행할 때 컨테이너 안에서 프로그램을 실행할 명령어 지정

![dockerfile](dockerfile.png)

- `FROM nginx:1.23` : Nginx 1.23 버전을 베이스 이미지로 지정
- `COPY index.html /usr/share/nginx/html/index.html` : index.html 파일을 이미지 안에 있는 `/usr/share/nginx/html`의 index.html로 덮어쓰기
- `CMD ["nginx", "-g", "daemon off;"]` : Nginx가 컨테이너 실행할 때 Nginx 웹 서버를 실행하도록 지정

![docker_build](docker_build.png)

`docker build -t 이미지명 Dockerfile경로`: 도커파일을 통해 이미지 빌드<br>
`-t 이미지명` : `-t`옵션 뒤에 빌드할 이미지의 이름 입력<br>
`Dockerfile경로` : 도커 파일이 저장되어 있는 경로를 지정해 이미지 빌드 가능

---

# 빌드 컨텍스트(Build Context)

### 실습목표: .dockerignore을 통해 빌드 컨텍스트 파일 관리

---

![dockerfile_ignore](dockerfile_ignore.png)

![dockerignore](dockerignore.png)

![ignore_result](ignore_result.png)

---
