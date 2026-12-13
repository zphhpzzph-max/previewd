FROM busybox:1.37
RUN mkdir /www && echo "outside-one" >/www/index.html
RUN sleep 40
CMD ["httpd","-f","-p","8080","-h","/www"]
