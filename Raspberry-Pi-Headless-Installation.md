# Raspberry Pi Headless Installation

[← Back to Installation Guides](Getting-Started-installations) | [Home](Home)

---

This guide covers headless installation on Raspberry Pi or Orange Pi without a monitor or keyboard.

## Hardware Requirements

- Raspberry Pi or Orange Pi (512MB+ RAM recommended)
- MicroSD card (16GB+ recommended)
- Network connection (Ethernet or WiFi)

## Installation Steps

### 1. Update System

```bash
apt update && apt upgrade -y
```

*5-15 min wait

> dpkg-reconfigure tzdata

*choose your timezone

> apt install mariadb-server mariadb-client

*1-3 min wait



> mysql_secure_installation


`Enter current password for root (enter for none): Enter`

`Switch to unix_socket authentication [Y/n]: n`

`Change the root password? [Y/n]: y`

`New password: yourbestpassword`
`Re-enter new password: yourbestpassword`

`Remove anonymous users? [Y/n]: y`

`Disallow root login remotely? [Y/n] y`

`Remove test database and access to it? [Y/n] y`

`Reload privilege tables now? [Y/n] y`

`All done!  If you've completed all of the above steps, your MariaDB`
`installation should now be secure.`


> apt install apache2 php unzip

*1-3 min wait

> a2enmod rewrite

> systemctl restart apache2

> apt install php-mbstring php-xml php-mysql php-common php-gd php-json php-cli php-curl php-intl php-bcmath

*1-3 min wait

> apt install libapache2-mod-php

> a2enmod php8.1

**Note:** Adjust the PHP version (8.1, 8.2, 8.3, or 8.4) based on what's installed on your system. OSPOS requires PHP 8.1+.

> cd /var/www/html

> rm index.html

> wget https://github.com/opensourcepos/opensourcepos/releases/latest/download/opensourcepos.zip

> unzip opensourcepos.zip


*this command is one line:
> mysql -u root -e "CREATE SCHEMA ospos;CREATE USER 'admin'@'%' IDENTIFIED BY 'pointofsale';GRANT ALL PRIVILEGES ON ospos . * TO 'admin'@'%' IDENTIFIED BY 'pointofsale' WITH GRANT OPTION;FLUSH PRIVILEGES;"

**(Older versions only)** Import database schema:
> mysql -u admin -ppointofsale -D ospos < /var/www/html/app/Database/database.sql

> **Note:** For current releases (stable and unstable), the database is created automatically on first run.

*5-20 sec wait


***

> nano /var/www/html/public/.htaccess

*Find that rule:

> RewriteRule ^(.*)$ index.php?/ [L]

*change to this one:

> RewriteRule ^(.*)$ /var/www/html/public/index.php?/ [L]


***


> nano /etc/apache2/apache2.conf

* in section to <Directory /var/www/>

change:
>   AllowOverride All
***


> nano /etc/php/8.1/apache2/php.ini

**Note:** Adjust the path for your PHP version (8.1, 8.2, 8.3, or 8.4)

*add this lines after [PHP]

`extension=intl`

`extension=gd`

`extension=openssl`

`extension=bcmath`

`extension=curl`

`extension=mysql`

`extension=gd2`


> systemctl restart apache2

***

Thats all! Now you can enter from your browser http://orange_pi_ip/

login: admin

password: pointofsale