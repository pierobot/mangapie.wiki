### LEMP

Follow the [https://github.com/pierobot/mangapie/wiki/Installation-(LEMP-Ubuntu-and-Debian)](LEMP guide), up until you reach the web server part. You will want to read the web server part on this page. Everything else will remain the same.

### Web server

Install apache and mod_xsendfile
``sudo apt install apache2 libapache2-mod-xsendfile``

Enable mods that will be required
``sudo a2enmod headers proxy_fcgi rewrite socache_shmcb ssl xsendfile``

Create the certificates for https. These will be self signed.
```
openssl req -x509 -days 365 -newkey rsa:2048 -keyout mangapie-key.pem -out mangapie-cert.pem
cp mangapie-{key,cert}.pem /etc/ssl/certs
```

Add a new config for mangapie and enable it
```
cd /etc/apache2/sites-available
sudo touch mangapie.conf
sudo ln -s ../sites-available/mangapie.conf ../sites-enabled/mangapie.conf
```

Edit mangapie.conf and configure to your desire. Here is an example. It's based off of [https://ssl-config.mozilla.org/](Mozilla's SSL config generator). Tweak to your server and openssl versions.
```apache2config

<VirtualHost mangapie:80>
	ServerName mangapie
	DocumentRoot /home/pierobot/github/mangapie/public
	
	RewriteEngine On
	RewriteRule ^(.*)$ https://%{HTTP_HOST}$1 [R=301,L]
</VirtualHost>

<VirtualHost mangapie:443>
	ServerName mangapie

	DocumentRoot /home/pierobot/github/mangapie/public

	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined

	Include conf-available/php7.3-fpm.conf

	<Directory /home/pierobot/github/mangapie/public>
		Options +MultiViews
		AllowOverride All
        	Require all granted

		XSendFile on
	</Directory>

	<Directory /home/pierobot/github/mangapie/public/public>
		XSendFilePath /home/pierobot/github/mangapie/storage/app/public
	</Directory>

    SSLEngine on
	SSLCertificateFile /etc/ssl/certs/mangapie.pem
	SSLCertificateKeyFile /etc/ssl/certs/mangapie.key
	
    Protocols h2 http/1.1

	Header always set Strict-Transport-Security "max-age=63072000"
</VirtualHost>
```

Reload apache
``sudo systemctl restart apache2``