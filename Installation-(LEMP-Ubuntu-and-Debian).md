# Warning

These instructions were written with Debian Buster in mind.
Your mileage may vary, especially if you use outdated packages.  
If you encounter any problems, check https://github.com/pierobot/mangapie/wiki/Common-Problems

# Install Dependencies

### composer

```
sudo apt-get install composer
```
**Note:** Composer will be outdated on some Debian distros. If you are running one, install using
```
curl -sS https://getcomposer.org/installer | php && mv composer.phar /usr/local/bin/composer && chmod +x /usr/local/bin/composer
```

### php-fpm

```
sudo apt-get install php7.3-{fpm,common,bcmath,curl,intl,mbstring,mysql,zip,xml}
```
If you will be running tests with phpunit, then you will also need ``php7.3-xdebug``.

### php-rar

- **PHP >= 7.3**
    - You will need to build the module yourself as PECL does not have the updated binaries with support for >= 7.3
    - You have the choice between the main repository and my fork which patches logic that results in corrupt images if they are >= 4 MiB
        - Main repository
          - ```bash
            git clone --single-branch --branch master https://github.com/cataphract/php-rar
            ```
        - My fork with patches
          - ```bash
            git clone --single-branch --branch patch/fix-incorrect-stream-size https://github.com/pierobot/php-rar
            ```
    Install required packages to build php modules:
    ```bash
    sudo apt install build-essential php7.3-dev
    ```
    Configure, build, and install php-rar
    ```bash
    cd ./php-rar
    phpize
    ./configure
    make
    sudo make install
    ```
    Create the symbolic link for the rar module.
    ```
    echo "extension=rar.so" | sudo tee --append /etc/php/7.3/mods-available/rar.ini
    sudo ln -s /etc/php/7.3/mods-available/rar.ini /etc/php/7.3/fpm/conf.d/20-rar.ini
    sudo ln -s /etc/php/7.3/mods-available/rar.ini /etc/php/7.3/cli/conf.d/20-rar.ini
    ```

- **PHP <= 7.2**
    ```
    sudo pecl install rar
    ```
    Create the symbolic link for the rar module.
    ```
    echo "extension=rar.so" | sudo tee --append /etc/php/7.3/mods-available/rar.ini
    sudo ln -s /etc/php/7.3/mods-available/rar.ini /etc/php/7.3/fpm/conf.d/20-rar.ini
    sudo ln -s /etc/php/7.3/mods-available/rar.ini /etc/php/7.3/cli/conf.d/20-rar.ini
    ```

### php-inotify

If your OS supports inotify, it is suggested you use this.
```
sudo pecl install inotify
```
Create the symbolic link for the inotify module.
```
echo "extension=inotify.so" | sudo tee --append /etc/php/7.3/mods-available/inotify.ini
ln -s /etc/php/7.3/mods-available/inotify.ini /etc/php/7.3/fpm/conf.d/20-inotify.ini
ln -s /etc/php/7.3/mods-available/inotify.ini /etc/php/7.3/cli/conf.d/20-inotify.ini
```

### php-gd or php-imagick

You can choose to install either one. I recommend gd.
```
sudo apt-get install php7.3-gd
```
or  
```
sudo apt-get install php7.3-imagick
```

### redis-server

Install redis-server.
```
sudo apt install redis-server
```

### Restart php-fpm
```
sudo systemctl restart php7.3-fpm
```

# DBMS

### MySQL

Install MySQL or MariaDB server. I recommend mariadb.
```
sudo apt-get install mariadb-server
```
or  
```
sudo apt-get install mysql-server
```
Lastly, run the helper to improve security for both mysql and mariadb
```
mysql_secure_installation
```

Create a user and database
```
sudo mysql
```
To change the user, replace ``mangapie`` with what you want.  
To change the password, replace ``password`` with what you want.
```
create database mangapie; create user 'mangapie'@'localhost' identified by 'password'; grant all privileges on mangapie.* to 'mangapie'@'localhost'; flush privileges; quit;
```

# Install mangapie

Clone and install
```
git clone https://github.com/pierobot/mangapie && cd mangapie
```
Create the .env file and edit the APP_URL and DB fields in the .env file.
Additionally, make sure to set APP_DEBUG to false.
```
cp .env.example .env
```
Open the .env file with your favorite editor and change ``CACHE_DRIVER`` to ``redis``.

If you want to get email notifications whenever a new archive is added, then
set ``APP_MAIL_NOTIFICATIONS`` to ``true``.

Set ``APP_WEB_SERVER`` to your origin server. In this guide's case, it should be ``nginx``.

Finally, install the packages.
```
composer install --no-dev
```
### Grant privileges

You must run these from the root directory of mangapie.
```
sudo chown -R www-data:www-data storage
sudo chmod -R ug+w storage
sudo chown -R www-data:www-data bootstrap/cache
sudo chmod -R ug+w bootstrap/cache
```

# Web server

### Nginx
Install nginx
```
sudo apt-get install nginx
```
Create the certificates for https. These will be self signed.
```
sudo mkdir /etc/nginx/certs
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/nginx/certs/mangapie.key -out /etc/nginx/certs/mangapie.crt
```
Add a new site for mangapie and enable it
```
cd /etc/nginx/sites-available
sudo touch mangapie
sudo ln -s ../sites-available/mangapie ../sites-enabled/mangapie
```
Edit mangapie and configure to your taste.
Here is an example of how I have mine. It's based off of [Mozilla's SSL config generator.](https://mozilla.github.io/server-side-tls/ssl-config-generator). Tweak to your server and openssl versions.
**Make sure to replace ``root`` below with the path you have mangapie in.  
Also be sure that php7.3-fpm.sock below is correct. It will usually be enough to change it to your version of PHP.**
```
# Server config for sites-enabled/default
server {
    listen 80 default_server;
    listen [::]:80 default_server;

    # Redirect all HTTP requests to HTTPS with a 301 Moved Permanently response.
    return 301 https://$host$request_uri;
}

# Server config for sites-enabled/mangapie
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name mangapie;
    root /var/www/mangapie/public;
    index index.php;

    ssl_certificate /etc/nginx/certs/mangapie.crt;
    ssl_certificate_key /etc/nginx/certs/mangapie.key;
    ssl_session_timeout 1d;
    ssl_session_cache shared:SSL:50m;
    ssl_session_tickets off;

    # modern configuration. tweak to your needs.
    ssl_protocols TLSv1.2;
    ssl_ciphers 'ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES256-SHA384:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA256';
    ssl_prefer_server_ciphers on;

    # HSTS (ngx_http_headers_module is required) (15768000 seconds = 6 months)
    add_header Strict-Transport-Security max-age=15768000;

    # OCSP Stapling ---
    # fetch OCSP records from URL in ssl_certificate and cache them
    ssl_stapling on;
    ssl_stapling_verify on;

    location / {
        try_files $uri $uri/ /index.php$is_args$args;
    }

    location ^~ /public {
        internal;
        alias /var/www/mangapie/storage/app/public/;
    }

    location ~ \.php$ {
        try_files $uri =404;

        include fastcgi.conf;
        fastcgi_index index.php;
        fastcgi_pass unix:/run/php/php7.3-fpm.sock;
    }
}
```
### Reload nginx

```
sudo systemctl reload nginx
```
# Mangapie

### Environment

Initialize mangapie
```
php artisan mangapie:init
php artisan config:cache
```

If you chose to install ``php-imagick`` then change the following line in ``config/image.php``
```
'driver' => 'gd'
```
to
```
'driver' => 'imagick'
```

### Auto-updating your libraries

There are two methods you can use.

#### inotify

You will receive nearly instant events whenever directories and files are added or removed.
This will require you to have a console running in the background.
``php artisan mangapie:watch``

Increase ``max_user_instances`` and ``max_user_watches`` to avoid reaching limits on inotify descriptors with large libraries. You can do this by adding the following lines to ``/etc/sysctl.conf``.
```
fs.inotify.max_user_instances=256
fs.inotify.max_user_watches=65536
```
You probably don't need that many watches but I doubt the kernel allocates all that at once anyways :man_shrugging:

Finally, apply the new config.
```
sudo sysctl -p
```

#### Scheduled scans

If your OS does not have inotify, or you simply don't wish to use it.

Add a new task for automatically updating your libraries using ``crontab -e``.
Add ``* * * * * php /your/path/to/mangapie/artisan schedule:run >> /dev/null 2>&1`` to the end and save.
The above line will update your library every minute. Tweak to your desires.

#### Queue worker

**Important: The queue worker must be run as the web user.**
``sudo -u www-data sh -c "php /var/www/mangapie/artisan queue:work --timeout=0 --tries=1"``
You will have to restart this process if you update mangapie.

### Browse

**Note:** If you are using self-signed certificates, Chrome, Chromium, and Iridium will not cache certain resources. See
issue [110649](https://bugs.chromium.org/p/chromium/issues/detail?id=110649) and [103875](https://bugs.chromium.org/p/chromium/issues/detail?id=103875).
Open the site in your favorite browser and log-in with the following credentials:
```
username: dev
password: dev
```

* **Important**: Change the dev password ``User->Settings->Edit``
* Add a library ``Admin->Libraries->Create`` and scan it with the update button in the modify tab.
* Optionally, create a separate user