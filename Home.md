Welcome to the mysql-Dockfile wiki!
FROM alpine:3.7
LABEL MAINTAINER="h_find@163.com"
COPY localtime /etc
RUN baseurl="https://mirrors.ustc.edu.cn/alpine/v3.7" && \
    repo="/etc/apk/repositories" && \
    echo "$baseurl/main/" > $repo && \
    echo "$baseurl/community/" >> $repo && \
    apk update && \
    apk upgrade && \
    apk add curl
