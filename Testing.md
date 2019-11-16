### Database
Mangapie runs its tests in a separate database called 'mangapie_tests'.  
Therefore, you must create it.
```bash
mysql -u root -p
create database mangapie_tests;
grant all privileges on mangapie_tests.* to 'mangapie'@'localhost';
flush privileges;
quit
```

### Config
In order for the test environment to be loaded properly, you **must clear** your config cache.  
``php artisan config:clear``

Failure to do so will cause your production database to be wiped because the  
``DatabaseMigrations`` trait calls ``php artisan migrate:fresh``.

### Running
If you're looking to run all the tests:  
``./vendor/bin/phpunit --configuration=phpunit.xml.dist``

If you're looking to run a specific test:  
``./vendor/bin/phpunit --configuration=phpunit.xml.dist UnitTest tests/Unit/SomeTest.php``

If you'd like to see coverage results, just add ``--coverage-html=coverage`` to the command  
and a new folder called coverage will be created.