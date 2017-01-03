## Install nginx

If you have **NO** prior nginx installation please run:
```
sudo apt-get install nginx-light
```
## Philosophy - Why to do it?
The whole philosophy behind this it that sometimes for various reasons we do not want our site to be accessible directly from the serving webserver some reasons are:

* Our server wants to run multiple sites hosted in Docker containers.
* To handle the website traffic in various ways.

Further explanations regarding with the difference between reverse proxy and proxy can be found on: http://stackoverflow.com/questions/224664/difference-between-proxy-server-and-reverse-proxy-server

## Setup an SSl vhost as reverse proxy on Debian and similar Linux Distos

At `/etc/nginx/sites-available` create a new text file. (The following commands must be executed as **root**)

```
cd /etc/nginx/sites-available
touch ^some_filename^
```

Using your favorite editor (vi,nano) add the following content:

`````
server {
	listen 80;
	server_name ^website_url^;
	rewrite ^ https://$server_name$request_uri? permanent;
}

server {
	
	listen 443 ssl;	

        ssl_certificate     ^certificate_path^;
       	ssl_certificate_key ^certificate_key^;
        ssl_protocols       TLSv1 TLSv1.1 TLSv1.2;
        ssl_ciphers         HIGH:!aNULL:!MD5;
	server_name ^website_url^;
	
	location / {
		proxy_http_version 1.1;
       		proxy_set_header Upgrade $http_upgrade;
       		proxy_set_header Connection 'upgrade';
       		proxy_set_header Host $host;
       		proxy_set_header X-Real-IP $remote_addr;
       		proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
       		proxy_set_header X-Forwarded-Proto $scheme;
       		proxy_cache_bypass $http_upgrade;

        	proxy_pass ^proxy_url^;
	}	
}
`````

Where:
* **^website_url^**: The url that the webserver will serve.
* **^certificate_path^**: The certificate path for ssl support.
* **^certificate_key^**: The key for the certificate above.
* **^proxy_url^**: The proxy url that the webserver will fetch the content to serve.