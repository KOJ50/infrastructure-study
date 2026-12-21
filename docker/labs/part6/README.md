# 이미지와 레이어(Layer)

### 실습목표: Docker 브릿지 네트워크 생성 및 컨테이너 간 통신 테스트

---

- `docker network ls` : Docker가 관리하는 네트워크의 리스트 조회
- `docker network inspect 네트워크명` : 해당 네트워크 상세 정보 조회
- `docker network create 네트워크명` : 새로운 네트워크 생성
- `docker network rm 네트워크명` : 특정 네트워크 삭제

![docker_virtual_network](docker_virtual_network.png)

### 네트워크 리스트 조회

![docker_network_list](docker_network_list.png)

![docker_network_addr](docker_network_addr.png)

- 172.17.0.0/16 => 172.17.0.0 ~ 172.17.255.255 범위를 의미
- 172.17.0.1 => 해당 도커 네트워크에 해당하는 도커 브릿지 IP 주소

### 네트워크 생성

![docker_network_create](docker_network_create.png)

![docker_network_create_addr](docker_network_create_addr.png)

- `--driver` => 브릿지 네트워크로 지정
- `--subnet` => 해당 네트워크가 사용할 IP 대역대 지정. 10.0.0.0/24 = 10.0.0.0 ~ 10.0.0.255
- `--gateway` => 브릿지의 주소 지정

![docker_network_all](docker_network_all.png)

### 컨테이너 간 통신

![cotainer_broadcast](cotainer_broadcast.png)

- `ping 172.0.0.2` : B -> A로 Ping 전송
- `ping 10.0.0.2` : B -> C로 Ping 전송 => 응답하지 않음

---
