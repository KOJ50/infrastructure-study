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

# 도커파일(Dockerfile) 지시어

### 실습목표: Dockerfile에서 사용하는 지시어들 사용

---

### 기본 Dockerfile 지시어

- `FROM 이미지명` : 새롭게 빌드할 이미지에 기반이 되는 베이스 이미지 지정
- `COPY 파일경로 복사할경로` : 빌드 컨텍스트로 전달된 파일을 기존 레이어에 복사 -> 복사하면서 새로운 레이어 생성
- `RUN 명령어` : 컨테이너 안에서 명령어를 실행하고 결과를 새로운 레이어로 저장
- `CMD ["명령어"]` : 컨테이너가 실행될 때 기본 명령어 지정 => 컨테이너의 실행 때만 사용되기 때문에 별도의 이미지 레이어를 추가하지 않음

`docker build -f 도커파일명 -t 이미지명 Dockerfile경로` : `-f` 옵션 => 도커 파일의 이름이 도커파일이 아닌 경우, 빌드에 사용할 도커 파일의 이름 지정

![dockerfile-basic](dockerfile-basic.png)

=> Node.js가 설치되어 있지 않거나 버전이 달라도 -> 도커를 활용하면 Node.js가 컨테이너 이미지를 통해서 Node.js 애플리케이션 빌드·실행 가능

### 시스템과 관련된 지시어

- `WORKDIR 폴더명` : 다음 명령어들이 작업할 디렉터리 지정 가능. WORKDIR 다음에 나오는 지시어들은 지정한 디렉터리 기준으로 명령어 수행
- `USER 유저명` : 명령어를 사용할 기본 사용자 지정<br>
  도커 컨테이너가 실행될 때 기본적으로 명령어들이 루트 사용자로 실행 => 실행된 프로세스가 많은 권한을 가질 수 있어 컨테이너가 필요 이상의 권한을 가지지 않도록 USER 지시어로 조절
- `EXPOSE 포트번호` : 컨테이너가 실행될 때 사용할 네트워크의 포트 기재<br>
  도커 파일을 읽는 다른 사람에게 애플리케이션이 사용하는 포트를 문서처럼 기재하기 위함 => 소스코드를 보지 않아도 Docker 파일만 가지고도 포트 확인 가능

### 환경변수와 관련된 지시어

- `ARG 변수명 변수값` : 이미지 빌드 시점의 환경 변수 설정 (`docker build --build-arg 변수명=변수값`)
- `ENV 변수명 변수값` : 이미지 빌드 및 컨테이너 실행 시점의 환경 변수 설정 (`docker run -e 변수명=변수값`)

**ARG와 ENV의 차이** : 컨테이너를 실행할 때 환경변수가 유지되는지에 대한 여부<br>

- ARG로 지정한 환경변수 = 도커 빌드 명령으로 이미지를 빌드할 때만 사용
- ENV로 지정한 환경변수 = 도커 빌드 뿐만 아니라 이미지를 컨테이너로 실행할 때까지 지속적으로 유지

- `ENTRYPOINT ["명령어"]` : 고정된 명령어를 지정
- `CMD ["명령어"]` : 컨테이너 실행 시 실행 명령어 지정

![entrypoint_cmd](entrypoint_cmd.png)

---

# 멀티 스테이지 빌드(Multi-Stage Build)

### 실습목표: 도커 파일에서 멀티스테이지 적용

---

![dockerfile_multi_stage](dockerfile_multi_stage.png)

1. Maven 이미지에서 COPY 명령을 사용해 pom.xml과 src 폴더를 복사
2. `mvn clean package` 명령을 사용해서 jar 파일 생성
3. jar 파일은 Maven 이미지의 Target 폴더에 생성
4. `COPY --from=build /app/target/*.jar ./app.jar` 으로 파일 복사

![multi_stage_result](multi_stage_result.png)

---
