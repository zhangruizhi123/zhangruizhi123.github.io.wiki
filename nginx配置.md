
#user  nobody;
worker_processes  1;

#error_log  logs/error.log;
#error_log  logs/error.log  notice;
#error_log  logs/error.log  info;

#pid        logs/nginx.pid;


events {
    worker_connections  1024;
}


http {
    include       mime.types;
    default_type  application/octet-stream;

    #log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
    #                  '$status $body_bytes_sent "$http_referer" '
    #                  '"$http_user_agent" "$http_x_forwarded_for"';

    #access_log  logs/access.log  main;

    sendfile        on;
    #tcp_nopush     on;

    #keepalive_timeout  0;
    keepalive_timeout  65;

    gzip  on;
    
    #服务器1
    upstream service1{
    sticky expires=1h;
  	#ip_hash;#设置iphash
  	server 192.168.187.129:8080;
  	server 192.168.187.128:8080;
    }
    
    upstream service2{
    sticky expires=1h;
  	#ip_hash;#设置iphash
  	server 119.23.221.173;
  	server 119.23.221.173;
    }
    server {
        listen       80;
        server_name  localhost;

        location / {
            root   html;
            index  index.html index.htm;
        }
        error_page   500 502 503 504  /50x.html;
        location = /50x.html {
            root   html;
        }

       
    }
    
    #解析域名
       server{
      	listen 80;
      	server_name www.zhang8.com;
         location /{
      		root html;
      		index index.html index.htm;
      		proxy_pass http://service1;
         #下面的一定要添加，不然出现问题，后台无法获取项目的路径
          proxy_set_header Host $host;  
          proxy_set_header X-Real-IP $remote_addr;  
          proxy_set_header REMOTE-HOST $remote_addr;  
          proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;  

      	}
       }
       
       server{
      	listen 80;
      	server_name www.zhang9.com;
         location /{
      		root html;
      		index index.html index.htm;
      		proxy_pass http://service2;
         #下面的一定要添加，不然出现问题，后台无法获取项目的路径
          proxy_set_header Host $host;  
          proxy_set_header X-Real-IP $remote_addr;  
          proxy_set_header REMOTE-HOST $remote_addr;  
          proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;  

      	}
       }



}
