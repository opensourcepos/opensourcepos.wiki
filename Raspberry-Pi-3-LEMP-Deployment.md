# Raspberry Pi 3 Model B LEMP Deployment

[← Back to Installation Guides](Getting-Started-installations) | [Home](Home)

---

> **NOTE:** This guide uses outdated PHP versions. PHP 8.1 to 8.4 is required. Please adapt the PHP version numbers accordingly.

This guide covers deploying with LEMP (Linux, Nginx, MariaDB, PHP) on Raspberry Pi 3 Model B.

For modern PHP versions on Raspberry Pi, you may need to add a repository like `ppa:ondrej/php` on Ubuntu-based systems or use your distribution's package manager.

## 1. Update System

```bash
sudo apt update && sudo apt upgrade
```

`sudo apt-get update`

`sudo apt-get upgrade`

# 3. Install Nginx Web Server

`sudo apt-get install nginx`

`sudo systemctl enable nginx`

`sudo systemctl start nginx`

`systemctl status nginx`

Now in your browser’s address bar, type `http://localhost` or `http://127.0.0.1` and hit enter

You will see "Welcome to nginx!, that means nginx installed and running successfully.

Now, we need to make www-data (Nginx user) as the owner of web root directory

`sudo chown www-data /var/www/html -R`

# 4. Install MariaDB

`sudo apt-get install mariadb-server mariadb-client`

MariaDB will ask you to set root user's password, provide it and confirm it.

`sudo systemctl enable mysql`


# 5. Install PHP

`sudo apt-get install php-fpm php-mbstring php-mysql php-common php-gd php-cli php-curl php-intl php-bcmath php-xml`

`sudo systemctl start php8.1-fpm`

`systemctl status php8.1-fpm`

# 6. Create a Default Nginx Server Block File

### Remove the "default.conf" symlink in "sites-enabled" directory

`sudo rm /etc/nginx/sites-enabled/default`

### create a new default server block file under /etc/nginx/conf.d/ directory

`sudo nano /etc/nginx/conf.d/default.conf`

### Paste the following text into the file, save and close the file
```
server {
		server_name localhost;
		root /var/www/html/;
		index index.php index.html index.htm;

		location / {
			try_files $uri $uri/ /index.php;
		}
    
		location /opensourcepos {
			try_files $uri $uri/ /opensourcepos/public/index.php;
		}
	
		location ~* ^.+.(jpg|jpeg|gif|css|png|js|ico|xml)$ {
			expires  15d;
		}

		location ~ \.php$ {
			include /etc/nginx/fastcgi_params;
			fastcgi_index  index.php;
			fastcgi_param  SCRIPT_FILENAME  /var/www/html/$fastcgi_script_name;
			fastcgi_param  REQUEST_URI      $request_uri;
			fastcgi_param  QUERY_STRING     $query_string;
			fastcgi_param  REQUEST_METHOD   $request_method;
			fastcgi_param  CONTENT_TYPE     $content_type;
			fastcgi_param  CONTENT_LENGTH   $content_length;
			fastcgi_pass unix:/var/run/php/php-fpm.sock;
		}
	}
```

### Test nginx configuration and reload it

`sudo nginx -t`

`sudo service nginx restart`


# 7. Test PHP

`php --version`

**Test PHP-FPM, create a php_info.php file in the Web root directory**

`sudo nano /var/www/html/php_info.php`

Paste the following code to the file:

`<?php phpinfo(); ?>`

Now in the browser address bar, enter `localhost/php_info.php`. You should see your server’s PHP information. This means PHP is workinging fine. For your server’s security, you should delete `php_info.php` file now.


# 8. Install 'Adminer'

Download Adminer from this page:

https://www.adminer.org/

Place it in var/www/html folder. To access it, type in your browser `localhost/adminer-x.x.x.php`

**NOTE:** x.x.x stands for Adminer version, you have downloaded.


# 9. Deploy OSPOS

Now download, extract and place `opensourcepos` to var/www/html. 
Don't forget to rename it as **opensourcepos**.
Create a new Database using Adminer.
Rename your Application/config/database.php.tmpl to **database.php**.
Provide database connection credentials by editing the **database.php** file.
Type in your browser `http://localhost/opensourcepos/public`.


**ENJOY!**

If you have any issue, please post in the **Issues** section.




