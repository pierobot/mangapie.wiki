### Updating PHP versions
The steps to update are pretty much the same as those from the installation.
Install the required php version and extensions and make sure you update the fpm socket path in your nginx config file.

If you have a queue worker or watcher running then you will need to close them prior to updating and then start them afterwards.

### Update the repository
```
php artisan down
git pull
php artisan up
```

### Update dependencies and re-init
```
composer install
composer dump
php artisan mangapie:init
```

### Read the wiki again for changes in packages that need to be installed