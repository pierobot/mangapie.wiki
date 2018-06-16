### Database
Mangapie runs its tests in a separate database called 'mangapie_testing'.  
Therefore, you must create it.
```bash
mysql -u root -p
create database mangapie_testing;
grant all privileges on mangapie_testing.* to 'mangapie'@'localhost';
flush privileges;
quit
```

### Config
In order for the test environment to be loaded properly, you **must clear** your config cache.  
``php artisan config:clear``

### Running
If you're looking to run all the tests:  
``./vendor/phpunit/phpunit/phpunit``

If you're looking to run a specific test:  
``./vendor/phpunit/phpunit/phpunit tests/Unit/SomeTest.php``

If you'd like to see coverage results, just add ``--coverage-html=coverage`` to the command  
and a new folder called coverage will be created.