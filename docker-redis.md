## docker 이미지 추가 후 컨테이너 생성

1. docker 이미지 추가
`docker pull redis:latest`
2. docker 실행 `docker run -d -p 6379:6379 --name=redis redis:latest`
- `-p 6379:6379` : host의 6379(앞)포트를 컨테이너의 6379포트와 매핑
- `--name=redis` : 컨테이너 이름 지정
- `redis:lastet` : 이미지 이름

## docker 컨테이너 실행
1. `docker start redis` : 이전에 생성된 컨테이너 실행
- docker start [ContainerId] = `docker start 190f5481c0e6`
- 컨테이너 아이디 확인 `docker ps -a | grep redis` 맨앞에 나온 문자열이 컨테이너 아이디

## docker 실행 확인
1. 도커 실행 확인 : `docker ps | grep redis`
2. 도커 컨테이너 접속 : `docker exec -it redis /bin/bash`
3. redis-cli 실행 : 도커 컨테이너 접속 후 `redis-cli`를 입력하여 redis console로 이동
4. 상태 확인 : redis console에서 `info`입력하여 정상적으로 설치되고 실행중인지 확인 