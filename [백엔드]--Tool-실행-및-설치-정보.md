# 서버 구동

## Spring Boot
### For Window
1. gradlew bootRun 혹은 ./gradlew bootRun. 현 폴더 위치에 따라 이용

### For MacOS
1. ./gradlew build
2. cd build/libs
3. java -jar spring-first-0.0.1-SNAPSHOT.jar

## React
### For Window
1. npm 설치 -> 홈페이지에서 다운로드
2. yarn 설치 -> 터미널에서 npm install --global yarn
2-1. 설치 오류시 PowerShell 관리자 모드에서 get-ExecutionPolicy RemoteSigned, Set-ExecutionPolicy RemoteSigned 순서대로 입력
3. yarn 설치 -> 터미널에서 yarn 입력
4. 프로젝트 실행 -> front 터미널에서 yarn dev입력


# Redis 설치방법(Docker 버전)
## 참고 사이트
https://www.lainyzine.com/ko/article/a-complete-guide-to-how-to-install-docker-desktop-on-windows-10/ (도커 설치)
https://velog.io/@jh5253/Redis-%EC%99%B8%EB%B6%80%EC%A0%91%EA%B7%BC-%ED%97%88%EC%9A%A9Docker (redis 설치)

## 과정
1. Docker 설치
2. Dockerfile과 redis.conf를 한 폴더에 모아서 작성
3. 터미널 실행 후, 저장된 파일들이 있는 폴더로 이동 그리고 docker 이미지 빌드 -> docker build -t tennis-redis-img .
4. 이미지 실행 -> docker run -d -P --name tennis-redis tennis-redis-img <br>
docker run -d --name tennis-redis -p 6379:6379 redis -> 이거로 실행함(재학)<br>
5. 레디스 실행 -> docker exec -it tennis-redis redis-cli

## Dockerfile
FROM redis:latest
COPY ["redis.conf","/data/redis.conf"]
EXPOSE 6379
ENTRYPOINT ["redis-server","/data/redis.conf"]

## redis.conf
bind 0.0.0.0
port 6379

## application.properties
spring.redis.host=본인 PC IP
spring.redis.port=컨테이너 연결 PORT

## PORT 참고
![image](https://user-images.githubusercontent.com/84654605/233844380-94329951-2674-4420-a4dc-83b08c32a3ec.png)

## docker 컨테이너 ip확인 방법
터미널 접속 후, docker inspect 컨테이너명

