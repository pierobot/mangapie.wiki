# Installation
## This cache store does not support tagging 
You need to use a cache driver that supports tags.  
https://laravel.com/docs/5.5/cache#cache-tags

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
