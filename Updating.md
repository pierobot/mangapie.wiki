### Updating PHP versions
The steps to update are pretty much the same as those from the installation.
Install the required php version and extensions and make sure you update the fpm socket path in your nginx config file.


### Update the repository
```
php artisan down
git pull
php artisan up
```

### Restart the queue worker
Ctrl+C in the queue worker's terminal  
``php artisan queue:work``


### Update dependencies and re-init
```
composer install
php artisan mangapie:init
```

### Read the wiki again for changes in packages that need to be installed