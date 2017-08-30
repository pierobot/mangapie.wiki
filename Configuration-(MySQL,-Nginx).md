# DBMS
### MySQL
Install MySQL server.
```
sudo apt-get install mysql-server
```
# Web server
### Nginx
Install nginx
```
sudo apt-get install nginx
```
Add a new site for mangapie and enable it
```
cd /etc/nginx/sites-available/mangapie
touch mangapie
ln -s mangapie ../sites-enabled/mangapie
```
Edit mangapie and configure to your taste.  
Here is an example of how I have mine.
It allows me to access the site by LAN with a /mangapie url.
```
server {
        # change this IP or add another
	listen 127.0.0.1:80;
	server_name localhost;

	location /mangapie/ {
		proxy_pass http://127.0.0.1:8000/;
	}
}

server {
	listen 127.0.0.1:8000;
	server_name mangapie;
	root /home/pierobot/github/mangapie/;
	#access_log /home/pierobot/github/mangapie/nginx-log/access.log;
	#error_log /home/pierobot/github/mangapie/nginx-log/error.log;

	index index.php;

	location / {
		try_files $uri $uri/ /index.php$args;
	}

	location ~ \.php$ {
		try_files $uri =404;

		include fastcgi.conf;
		fastcgi_index index.php;
		fastcgi_pass unix:/run/php/php7.0-fpm.sock;
	}
}
```
# Mangapie
### Migration
Create the tables that mangapie needs.
```
php artisan migrate
```
### Browse
Open the site in your favorite browser and log-in with the following credentials:
```
username: dev
password: dev
```
