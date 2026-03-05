# Ubuntu 24.04/22.04 LTS or Linux Mint Installation

[← Back to Installation Guides](Getting-Started-installations)

---

**Note:** PHP 8.1 to 8.4 is required. PHP 7.4 and below is NOT supported.

Start with a fresh and clean install of either:
- Linux Mint 21.3
- Ubuntu 24.04 LTS
- Ubuntu 22.04 LTS

## Install LAMP Stack

`sudo add-apt-repository ppa:ondrej/php`

`sudo apt update`

`sudo apt-get install -y apache2 mariadb-server php php-curl php-mysql php-gd php-intl php-bcmath php-mbstring php-xml php-mysqli`

`sudo a2enmod rewrite`

`sudo phpenmod intl gd bcmath curl`

Edit the apache2.conf file with:

`sudo nano /etc/apache2/apache2.conf `

Modify the following section to set **AllowOveride** to **All**:

```
<Directory /var/www/>
	Options Indexes FollowSymLinks 
	AllowOverride All 
	Require all granted 
</Directory>
```

Reboot apache2:

`sudo systemctl restart apache2`

Remove the default index.html file:

`sudo rm /var/www/html/index.html`

Create the OSPOS user and database:

`sudo mysql -u root -e "CREATE SCHEMA ospos;CREATE USER 'admin'@'%' IDENTIFIED BY 'pointofsale';GRANT ALL PRIVILEGES ON ospos.* TO 'admin'@'%';FLUSH PRIVILEGES;"`

Download the latest version of OSPOS from the [releases section](https://github.com/opensourcepos/opensourcepos/releases)

Put the zip file in your Downloads folder then rename it to **ospos.zip**

Unzip all the files from the release zip file to /var/www/html/ folder.

`sudo unzip ~/Downloads/ospos.zip -d /var/www/html/`

Set file ownership:

`sudo chown -R www-data:www-data /var/www/html`

Load the database:

`mysql -u admin -ppointofsale -D ospos < /var/www/html/app/Database/database.sql`

Open your browser and go to http://localhost/public

Login as _**admin**_ with password _**pointofsale**_

This should upgrade the database and redirect you to log in again.

Login again as before and system should be operational.

Close your browser and secure the web folders:

`sudo chmod 750 /var/www/html/writable/logs`

`sudo chmod 750 /var/www/html/writable/uploads`

`sudo chmod 750 /var/www/html/writable/cache`

`sudo chmod 750 /var/www/html/public/uploads/item_pics`

`sudo chown -R www-data:www-data /var/www/html/writable`

Proceed to add Postfix if you need email service:

https://github.com/opensourcepos/opensourcepos/wiki/Setting-Up-OSPOS-with-Postfix-and-Gmail-SMTP-Server


