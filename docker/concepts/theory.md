# Docker Study

### Class: [개발자를 위한 쉬운 도커](https://www.inflearn.com/course/%EA%B0%9C%EB%B0%9C%EC%9E%90%EB%A5%BC-%EC%9C%84%ED%95%9C-%EC%89%AC%EC%9A%B4-%EB%8F%84%EC%BB%A4?cid=332726)

### Coursebook: [도커 딥 다이브]()

# Part 1. 가상화 기술

Hypervior과 Container 가상화 비교, 컨테이너 가상화 도구 중 하나인 도커 이해

컨테이너: 큰 서버를 효율적으로 나눠서 사용하기 위한 가상화 기술

## 서버

서버: 하드웨어에서 실행 중인 소프트웨어

![server_client](./part1/server_client.png)
서버: 항상 어떤 요청에 대한 결과 제공<br>
클라이언트: 서버에 무언가를 요청하는 주체

## 엔터프라이즈 서버 운영

![Enterprise Server Operations](./part1/enterprise_server_operations.png)

## 가상화 기술

- 실제로 존재하는 컴퓨터는 아니지만 마치 존재하는 것처럼 만들어주는 기술
- 물리적인 컴퓨팅 환경 내부에서 논리전인 컴퓨팅 환경을 만들 수 있는 기술

![virtualization](./part1/virtualization.png)

가상화 기술을 사용하면 ...

1. 한대의 컴퓨터에 여러 대의 논리적인 OS 환경을 만들 수 있음
2. 가상으로 만들어진 컴퓨터에는 사용자가 리소스를 직접 분배 가능
3. 리소스 분배 = 하나의 가상 OS가 사용할 수 있는 리소스의 최대값을 정해놓는 것

## 하이퍼바이저 가상화

![hypervisor1](./part1/hypervisor1.png)

- Host OS: 물리적인 서버에 설치되는 OS. 물리적인 하드웨어랑 연결
  하이퍼바이저 설치해서 가상환경을 만들 수 있음<br>
  Host OS의 자원을 격리해서 Guest OS를 실행
- Guest OS: Host OS의 리소스를 나눈 논리적인 공간
- 논리적으로 격리되어 있는 Guest OS = 가상머신
  가상머신에서 WAS, WEB, DB 같은 서버 프로그램을 프로세스로 실행

![hypervisor2](./part1/hypervisor2.png)

1. 엔터프라이즈 운영체제에서 서버에 Host OS 설치
2. 가상화 사용하기 위해 하이퍼바이저 설치
3. 가상머신을 만들어 Guest OS 실행
4. Guest OS에서 실제 실행을 원하는 프로세스 운영

Host OS와 Guest OS 종류가 다르면 Host OS는 Guest OS에서 전달받은 시스템콜 처리 불가<br>
=> 하이퍼바이저가 다른 커널 간의 언어 통역<br>
=> 하이퍼바이저 사용하면 격리된 공간을 만들어 Host OS와 다른 종류의 Guest OS 사용 가능

## 컨테이너 가상화

![container](./part1/container.png)

리눅스 커널이 제공하는 LXC라는 자체 격리 기술에서 출발<br>
LXC 기술 사용 => 커널의 자체 기능만 사용해서 격리된 공간 생성 가능

- 네임스페이스: 프로세스, 하드드라이브, 네트워크, 사용자, 호스트네임 같은 리소스를 나누는 기준의 역할
- CGroups: 프로세스가 사용하는 메모리와 CPU, 하드디스트, 네트워크, 벤드위스처럼 리소스의 사용량 배분

=> 컨테이너 가상화는 커널의 격리 기능을 활용하기 때문에 모든 컨테이너는 **Host OS의 커널을 공유해서 사용**

**하이퍼바이저 vs 컨테이너**
![comparison_virtualization](./part1/comparison_virtualization.png)

## 도커

![docker](./part1/docker.png)

컨테이너 플랫폼: Docker와 같은 컨테이너 가상화 도구

- 컨테이너 엔진: 사용자의 요청을 받아 컨테이너를 관리해주는 역할
- 컨테이너 런타임: 직접 커널과 통신하면서 실제로 격리된 공간을 만드는 역할

![docker_architecture](./part1/docker_architecture.png)

도커 => 클라이언트-서버 모델로 실행

- 도커 데몬(도커 D): 실제로 컨테이너 관리<br>
  Host OS에서 지속적으로 실행되면서 클라이언트 요청에 따라서 컨테이너 관리<br>
  Host OS의 커널의 기능을 활용해 컨테이너 관리<br>
  컨테이너를 관리하기 위해 API 명세서 제공
- Docker CLI: 클라이언트가 명령어를 입력하면 명령어를 서버의 API 양식에 맞게 만들어서 대신 전달

![docker_architecture2](./part1/docker_architecture2.png)

- 도커는 클라이언트-서버 모델로 실행
- 클라이언트는 CLI, 서버는 도커 데몬으로 구성
- 사용자는 CLI를 통해 간단한 명령어를 사용해서 컨테이너 관리
- 명령어를 실행하면 CLI는 API에 맞게 요청을 만들어 Docker 데몬으로 전달
- Docker 데몬은 컨테이너 런타임을 통해서 컨테이너 조작
- 결과를 CLI로 다시 전달
