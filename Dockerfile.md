# Dockerfile이란?


### Dockerfile은 Docker 이미지 설정 파일입니다 Dockerfile에 설정된 내용대로 이미지를 생성합니다


## Example
```
#base images
FROM node:10.15
 
#Dockerfile 을 생성/관리하는 사람
MAINTAINER Yunkyu Lee <gtv1523411@gmail.com>
 
# /app 디렉토리 생성
RUN mkdir -p /app
 
# /app 디렉토리를 WORKDIR 로 설정
WORKDIR /app
 
# 현재 Dockerfile 있는 경로의 모든 파일을 /app 에 복사
ADD . /app
 
# npm install 을 실행
RUN npm install
 
#환경변수 NODE_ENV 의 값을 development 로 설정
ENV NODE_ENV production
ENV PORT 3000
 
#가상 머신에 오픈할 포트
EXPOSE 3000
 
CMD [ "npm", "start" ]
```

보통의 Dockerfile은 위와 같이 구성됩니다


1. base가 될 image 파일을 정합니다
2. maintainer를 정합니다
3. baseimage 안에서 사용할 커맨드들을 작성합니다
4. 환경변수를 정합니다
5. 마지막 cmd는 build될 때 실행되지 않고, image가 실행되어 container로 올려졌을 때 실행됩니다. cmd가 많다면, 맨 마지막 문장만 실행됩니다
