### LEMP

Follow the [LEMP guide](https://github.com/pierobot/mangapie/wiki/Installation-(LEMP-Ubuntu-and-Debian)), up until you reach the web server part. You will want to read the web server part on this page. Everything else will remain the same.

### Web server

Install apache and mod_xsendfile  
``sudo apt install apache2 libapache2-mod-xsendfile``

Enable mods that will be required  
``sudo a2enmod headers proxy_fcgi rewrite socache_shmcb ssl xsendfile``

Create the certificates for https. These will be self signed.  
```
openssl req -x509 -days 365 -newkey rsa:2048 -keyout mangapie-key.pem -out mangapie-cert.pem
sudo cp mangapie-{key,cert}.pem /etc/ssl/certs
```

Add a new config for mangapie and enable it  
```
cd /etc/apache2/sites-available
sudo touch mangapie.conf
sudo ln -s ../sites-available/mangapie.conf ../sites-enabled/mangapie.conf
```

Edit mangapie.conf and configure to your desire. Here is an example. It's based off of [Mozilla's SSL config generator.](https://ssl-config.mozilla.org/). Tweak to your server and openssl versions.
**If you are using a version of PHP other than 7.3 then edit the ``Include conf-available/php7.3-fpm.conf`` line.**  
```apache2config
<VirtualHost mangapie:80>
	ServerName mangapie
	DocumentRoot /var/www/mangapie/public
	
	RewriteEngine On
	RewriteRule ^(.*)$ https://%{HTTP_HOST}$1 [R=301,L]
</VirtualHost>

<VirtualHost mangapie:443>
	ServerName mangapie

	DocumentRoot /var/www/mangapie/public

	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined

	Include conf-available/php7.3-fpm.conf

	<Directory /var/www/mangapie/public>
		Options +MultiViews
		AllowOverride All
        	Require all granted

		XSendFile on
	</Directory>

	<Directory /var/www/mangapie/public/public>
		XSendFilePath /var/www/mangapie/storage/app/public
	</Directory>

	SSLEngine on
	SSLCertificateFile /etc/ssl/certs/mangapie-cert.pem
	SSLCertificateKeyFile /etc/ssl/certs/mangapie-key.pem
	
	Protocols h2 http/1.1

	Header always set Strict-Transport-Security "max-age=63072000"
</VirtualHost>

SSLProtocol             all -SSLv3 -TLSv1 -TLSv1.1
SSLCipherSuite          ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384
SSLHonorCipherOrder     off
SSLSessionTickets       off

SSLUseStapling On
SSLStaplingCache "shmcb:logs/ssl_stapling(32768)"
```

Reload apache  
``sudo systemctl restart apache2``

**Keep following the LEMP guide until you reach the part where you edit your .env file. You will need to add:**  
```
APP_WEB_SERVER=apache
```