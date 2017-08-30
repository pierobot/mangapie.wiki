# Install Dependencies
### composer
```
sudo apt-get install composer
```
### php-fpm
```
sudo apt-get install php7.0-fpm, php7.0-common
```
### php-curl
```
sudo apt-get install php7.0-curl
```
### php-xml
```
sudo apt-get install php7.0-xml
```
### php-intl
libicu, which php-intl depends on, should be installed by default on Ubuntu but just in case it's not
```
sudo apt-get install libicu57
```
Install the php-intl package
```
sudo apt-get install php7.0-intl
```
### php-rar
If you don't have the php-dev package install it for phpize
```
sudo apt-get install php7.0-dev
```
Clone, make, and install the php-rar module. (You can also download from https://pecl.php.net/package/rar)
```
git clone https://github.com/cataphract/php-rar && php-rar
phpize && ./config && make && sudo make install
```
Create the symbolic link for the rar module.
```
echo "extension=rar.so" > /etc/php/7.0/modules-available/rar.ini
ln -s /etc/php/7.0/modules-available/rar.ini /etc/php/7.0/cli/conf.d/
```
Restart php-fpm
```
sudo systemctl restart php7.0-fpm
```
# Install mangapie
Clone and install
```
git clone https://github.com/pierobot/mangapie && cd mangapie
composer install
```
