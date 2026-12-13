FROM busybox:1.37
RUN mkdir /www && echo "same-one" >/www/index.html
CMD ["httpd","-f","-p","8080","-h","/www"]
