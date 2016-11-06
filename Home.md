Welcome to the UCFP wiki!

To run the UCFP website, you need following
- Apache HTTPD webserver
- Mysql 
- PHP

Interaction with database expects certain tables with expected schema be present in database ucfp. To create schema and database just run below. Make sure you have created a database named ucfp.

mysql -u <username> -p ucfp < ./schema/schema.sql


To run website, clone the repo using following command.

git clone https://github.com/tnbob/UCFP

Code will be in directory UCFP.

Copy everything to your webserver document root OR symlink document root to UCFP.

In your favorite browser navigate to - localhost/land.php

And start contributing! :-)
