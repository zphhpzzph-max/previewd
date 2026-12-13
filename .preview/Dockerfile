FROM busybox:1.37
RUN mkdir /www && echo "same-one" >/www/index.html
RUN sleep 90
CMD ["httpd","-f","-p","8080","-h","/www"]
