FROM nginx:alpine
LABEL maintainer="EmilPUT@users.noreply.github.com"
LABEL autor="Emil Sikorski" data="2026-12-13"
RUN apk add --no-cache nodejs npm && npm install -g htmlhint
COPY . /usr/share/nginx/html
RUN date > /usr/share/nginx/html/build.txt
RUN htmlhint /usr/share/nginx/html/index.html
EXPOSE 80