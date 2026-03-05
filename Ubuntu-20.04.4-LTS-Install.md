**Note:** Ubuntu 20.04.4 LTS has reached end of standard support. For new installations, we recommend Ubuntu 24.04 LTS or 22.04 LTS which have PHP 8.1+ available natively. OSPOS requires PHP 8.1 to 8.4.

1. Start with Vanilla build Ubuntu 20.04.4 LTS (or preferably Ubuntu 22.04/24.04 LTS)
2. sudo apt update
3. sudo apt install mariadb-server
4. sudo mysql_secure_installation
5. root PW : *************
6. Install Apache2
7. Install PHP 8.1+ (if on Ubuntu 20.04, you may need to add a PPA like `ppa:ondrej/php`):
   - php-curl
   - php-mysql
   - php-gd
   - php-intl
   - php-bcmath
   - php-mbstring
   - php-xml
8. sudo a2enmod rewrite
9. systemctl restart apache2
10. sudo apt install libapache2-mod-php
11. sudo a2enmod php8.1 (or php8.2, php8.3, php8.4 depending on installed version)
12. CD /var/www/html
13. Download the latest release from https://github.com/opensourcepos/opensourcepos/releases
14. Extract all files to /var/www/html
15. Executed mysql -u root -e "CREATE SCHEMA ospos;CREATE USER 'admin'@'%' IDENTIFIED BY 'pointofsale';GRANT ALL PRIVILEGES ON ospos.* TO 'admin'@'%' IDENTIFIED BY 'pointofsale' WITH GRANT OPTION;FLUSH PRIVILEGES;"
16. Executed sudo mysql -u admin -ppointofsale -D ospos < /var/www/html/app/Database/database.sql
17. Edited .htaccess in \public to reflect: RewriteRule ^(.*)$ /var/www/html/public/index.php?/$1 [L]
18. systemctl restart apache2
19. Edited /etc/apache2/apache2.conf to include 
AllowOverride All Directory /var/www/>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
</Directory>
20. systemctl restart apache2

21. sudo nano /etc/php/8.1/apache2/php.ini (adjust path for your PHP version)

22. enabled or added the following:
extension=intl
extension=gd
extension=openssl
extension=bcmath
extension=curl
extension=mysql

23. systemctl restart apache2