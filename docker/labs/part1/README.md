# 컨테이너 실행

### 실습목표: Nginx 웹서버 컨테이너 실행 및 Nginx 컨테이너가 제공하는 웹페이지에 접속

![part1](part1.png)

웹서버 => 웹브라우저에서 웹페이지 제공<br>
주소를 입력하는 것 => 브라우저를 통해서 웹 서버로 요청을 보내는 것

`docker version` : Client, Server의 버전 및 상태 확인<br>
`docker info` : 플러그인, 시스템 상세 정보 확인

`docker run (실행옵션) 이미지명` : 컨테이너 실행 명령<br>
실행옵션 = 여러가지 컨테이너를 실행할 때 옵션들을 지정 가능 (컨테이너 이름 지정, 컨테이너 접속 포트 지정 등등..)<br>
이미지명 = 필수로 이미지의 이름을 지정해줘야 함

`docker run -p 80:80 --name hellonginx nginx`<br>
`-p 80:80` = 호스트의 80번 포트와 컨테이너의 80번 포트 연결<br>
`--name hellonginx` = 컨테이너 이름 지정<br>
`nginx` = 사용할 도커 이미지명

`docker rm 컨테이너명/ID` : 컨테이너 삭제 명령<br>
`docker rm hellonginx`
