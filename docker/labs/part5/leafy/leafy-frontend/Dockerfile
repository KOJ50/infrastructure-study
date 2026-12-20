# Use node:14 as the build image 
# 빌드 이미지로 node:14 지정
FROM node:14 AS build

WORKDIR /app

# Copy the source code from the build context into the working directory, install the libraries, and build
# 빌드 컨텍스트의 소스코드를 작업 디렉토리로 복사, 라이브러리 설치 및 빌드
COPY . /app
RUN npm ci
RUN npm run build

# Use nginx 1.21.4 as the runtime image and grant permissions on /usr/share/nginx/html
# 런타임 이미지로 nginx 1.21.4 지정, /usr/share/nginx/html 폴더에 권한 추가
FROM nginx:1.21.4-alpine

# Copy the dist folder built in the build image into the nginx image
# 빌드 이미지에서 생성된 dist 폴더를 nginx 이미지로 복사
COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80
ENTRYPOINT ["nginx"]
CMD ["-g", "daemon off;"]
