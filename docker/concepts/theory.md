# Docker Study

- Class: [개발자를 위한 쉬운 도커](https://www.inflearn.com/course/%EA%B0%9C%EB%B0%9C%EC%9E%90%EB%A5%BC-%EC%9C%84%ED%95%9C-%EC%89%AC%EC%9A%B4-%EB%8F%84%EC%BB%A4?cid=332726)
- Coursebook: [도커 딥 다이브]()

# Part 1. 가상화 기술

Hypervior과 Container 가상화 비교, 컨테이너 가상화 도구 중 하나인 도커 이해

컨테이너: 큰 서버를 효율적으로 나눠서 사용하기 위한 가상화 기술

## 서버

서버: 하드웨어에서 실행 중인 소프트웨어

![server_client](server_client.png)
서버: 항상 어떤 요청에 대한 결과 제공<br>
클라이언트: 서버에 무언가를 요청하는 주체

## 엔터프라이즈 서버 운영

![Enterprise Server Operations](enterprise_server_operations.png)

## 가상화 기술

- 실제로 존재하는 컴퓨터는 아니지만 마치 존재하는 것처럼 만들어주는 기술
- 물리적인 컴퓨팅 환경 내부에서 논리전인 컴퓨팅 환경을 만들 수 있는 기술

![Enterprise Server Operations](enterprise_server_operations.png)
가상화 기술을 사용하면 ...

1. 한대의 컴퓨터에 여러 대의 논리적인 OS 환경을 만들 수 있음
2. 가상으로 만들어진 컴퓨터에는 사용자가 리소스를 직접 분배 가능
3. 리소스 분배 = 하나의 가상 OS가 사용할 수 있는 리소스의 최대값을 정해놓는 것
