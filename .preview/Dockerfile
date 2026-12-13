FROM busybox:1.37
RUN mkdir /www && echo "version-one" >/www/index.html
RUN echo "cannot find module x" && false
CMD ["httpd","-f","-p","8080","-h","/www"]
