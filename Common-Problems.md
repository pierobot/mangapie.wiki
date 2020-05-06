# Installation

## This cache store does not support tagging 

You need to use a cache driver that supports tags.  
https://laravel.com/docs/5.5/cache#cache-tags

# General

## Class 'Barryvdh\LaravelIdeHelper\IdeHelperServiceProvider' not found
You probably have ``APP_DEBUG`` set to ``true`` in your ``.env`` file.  
This requires the installation of dev dependencies. Simply run  
```
composer install
```
Once you are done debugging, set ``APP_DEBUG`` to ``false``, cache the config, and optionally remove the dev dependencies.
```
composer install --no-dev
php artisan config:cache
```

## Syntax error or access violation: 1071 Specified key was too long; max key length is 767 bytes
You are likely running an outdated version of mysql or mariadb.  
The easy fix is to replace the following in ``config/database.php``
```
'charset' => 'utf8mb4',
'collation' => 'utf8mb4_unicode_ci',
```
to
```
'charset' => 'utf8',
'collation' => 'utf8_unicode_ci',
```
**However, do note that this will mean your site will no longer be able to accept emojis.**


# Queue Workers

## UnexpectedValueException permission denied for log files

You must run the queue workers as the web user.  
``sudo -u www-data sh -c "php /var/www/mangapie/artisan queue:listen"``

# Corrupted Images

## RAR/CBR archives

There is a known bug in the rar package where images larger than ``RAR_CHUNK_BUFFER_SIZE`` will become corrupt.  
Looks like the maintainer is MIA.

For more information: https://bugs.php.net/bug.php?id=76592

## ZIP/CBZ archives

If the archive uses LZMA compression, then you're out of luck.  
``libzip``, which is used by PHP's zip package, does **not** support LZMA.
