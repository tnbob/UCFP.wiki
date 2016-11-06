Welcome to the UCFP wiki!

To run the UCFP website, you need following
- Apache HTTPD webserver
- Mysql 
- PHP

Interaction with database expects certain tables with expected schema be present in database ucfp. To create schema and database just run below. Make sure you have created a database named ucfp
mysql -u <username> -p ucfp < ./schema/schema.sql

Copy everything to your webserver document root and open localhost/land.php. 

if you are lucky and my webserver is running, you can check current status at (73 dot 140 dot 55 dot 48)
 
http://<ipaddress>/land.php
user dot ucfp AT gmail.com
passwd12

And start contributing! :-)
