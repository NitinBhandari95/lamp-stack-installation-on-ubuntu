# Part 2: Installing LAMP on Ubuntu 24.04

This part installs and tests every piece of the stack one at a time on a clean Ubuntu 24.04 LTS server. Ubuntu 24.04 ships Apache 2.4.58, MySQL 8.0 and PHP 8.3 in its default repositories, so everything here installs with plain `apt` and no third-party sources. By the end you will have Apache, MySQL and PHP working together and serving a page that reads from a database.

If you are new to LAMP, read [Part 1: What a LAMP Stack Is](01-theory.md) first.

## What you need before starting

- A fresh Ubuntu 24.04 LTS (Noble Numbat) server. 1 vCPU and 2 GB RAM is plenty for learning
- SSH access as a user with sudo
- Your cloud provider's firewall allowing port 22 from your own IP only, and ports 80 and 443 from anywhere

Throughout this guide `203.0.113.10` is the server IP and `example.com` is the domain. Replace them with your own.

## Step 1: Update the system

Before installing anything, bring the package list and the installed packages up to date so you are not building on top of known security holes.

**Command:**
```bash
sudo apt update
sudo apt upgrade -y
```

If the upgrade installed a new kernel, the file `/var/run/reboot-required` will exist. Reboot before going further.

**Command:**
```bash
ls /var/run/reboot-required && sudo reboot
```

## Step 2: Install Apache

**Command:**
```bash
sudo apt install apache2 -y
sudo systemctl enable --now apache2
systemctl status apache2 --no-pager
```

**Output:**
```text
● apache2.service - The Apache HTTP Server
     Loaded: loaded (/usr/lib/systemd/system/apache2.service; enabled; preset: enabled)
     Active: active (running) since Mon 2026-11-30 10:12:41 UTC; 5s ago
```

If you also use `ufw` on the server, Apache ships an application profile that opens ports 80 and 443 together. Always allow SSH before enabling ufw, otherwise you will lock yourself out.

**Command:**
```bash
sudo ufw allow OpenSSH
sudo ufw allow "Apache Full"
sudo ufw enable
sudo ufw status
```

Open `http://203.0.113.10` in a browser. You should see the Apache "It works" default page.

## Step 3: Install MySQL

**Command:**
```bash
sudo apt install mysql-server -y
sudo systemctl enable --now mysql
mysql --version
```

**Output:**
```text
mysql  Ver 8.0.43-0ubuntu0.24.04.1 for Linux on x86_64 ((Ubuntu))
```

Next run `mysql_secure_installation`. It removes the anonymous user, the test database and remote root login.

One thing to know before running it. On Ubuntu, the MySQL root user logs in through `auth_socket`, which means being the Linux root user is what lets you in, not a password. On recent MySQL 8.0 builds the script's "set root password" step can fail against this with an error saying `SET PASSWORD has no significance for user 'root'@'localhost'`, and then loop. The simple way round it is to answer no to the password step and yes to everything else. You can still reach MySQL as root with `sudo mysql`.

**Command:**
```bash
sudo mysql_secure_installation
```

## Step 4: Create a database and an application user

An application should never connect to MySQL as root. Give it its own database and a user that can only touch that database.

**Command:**
```bash
sudo mysql
```

```sql
CREATE DATABASE appdb CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'appuser'@'localhost' IDENTIFIED BY 'choose-a-strong-password';
GRANT ALL PRIVILEGES ON appdb.* TO 'appuser'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

Check that the new user can log in and sees only its own database.

**Command:**
```bash
mysql -u appuser -p -e "SHOW DATABASES;"
```

**Output:**
```text
+--------------------+
| Database           |
+--------------------+
| appdb              |
| information_schema |
| performance_schema |
+--------------------+
```

By default MySQL listens on `127.0.0.1` only. Leave it that way. Port 3306 should never be open to the internet.

## Step 5: Install PHP

`libapache2-mod-php` runs PHP inside Apache, and `php-mysql` is the driver PHP uses to talk to MySQL. The other packages are extensions that most PHP applications, WordPress included, expect to find.

**Command:**
```bash
sudo apt install php libapache2-mod-php php-mysql php-cli php-curl php-gd php-mbstring php-xml php-zip -y
php -v
```

**Output:**
```text
PHP 8.3.6 (cli) (built: Jul 14 2025 18:30:55) (NTS)
Copyright (c) The PHP Group
Zend Engine v4.3.6, Copyright (c) Zend Technologies
    with Zend OPcache v8.3.6, Copyright (c), by Zend Technologies
```

There are two ways to run PHP with Apache: `mod_php`, where PHP is loaded inside Apache, and `php-fpm`, where PHP runs as a separate service. Pick one. Running both at the same time only wastes memory. For a small server `mod_php` is the simpler choice, which is why this guide installs only that.

## Step 6: Set up a virtual host

Instead of putting files in the default `/var/www/html`, give the site its own folder and its own Apache config. This keeps things clean when you host more than one site later.

**Command:**
```bash
sudo mkdir -p /var/www/example.com
sudo chown -R $USER:www-data /var/www/example.com
sudo nano /etc/apache2/sites-available/example.com.conf
```

```apache
<VirtualHost *:80>
    ServerName example.com
    ServerAlias www.example.com
    DocumentRoot /var/www/example.com

    <Directory /var/www/example.com>
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/example.com_error.log
    CustomLog ${APACHE_LOG_DIR}/example.com_access.log combined
</VirtualHost>
```

`AllowOverride All` lets the application's own `.htaccess` file work, which WordPress needs for clean URLs. That also needs `mod_rewrite` switched on. Enable the new site, disable the default one, and always run a config test before reloading so a typo does not take Apache down.

**Command:**
```bash
sudo a2enmod rewrite
sudo a2ensite example.com.conf
sudo a2dissite 000-default.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
```

**Output:**
```text
Syntax OK
```

## Step 7: Check that Apache runs PHP

**Command:**
```bash
echo "<?php phpinfo();" > /var/www/example.com/info.php
```

Open `http://203.0.113.10/info.php`. You should see the PHP information page. It reveals a lot about the server, so delete it as soon as you have checked it.

**Command:**
```bash
rm /var/www/example.com/info.php
```

## Step 8: Check that PHP can talk to MySQL

This step proves all four parts are working together. Create a small table, add one row, and read it back from PHP.

**Command:**
```bash
mysql -u appuser -p appdb -e "CREATE TABLE greetings (id INT AUTO_INCREMENT PRIMARY KEY, msg VARCHAR(100)); INSERT INTO greetings (msg) VALUES ('Hello from MySQL');"
nano /var/www/example.com/dbtest.php
```

```php
<?php
$pdo = new PDO('mysql:host=localhost;dbname=appdb;charset=utf8mb4', 'appuser', 'choose-a-strong-password');
foreach ($pdo->query('SELECT msg FROM greetings') as $row) {
    echo $row['msg'];
}
```

**Command:**
```bash
curl http://203.0.113.10/dbtest.php
```

**Output:**
```text
Hello from MySQL
```

That one line is the whole stack working: the request came in through Apache, PHP ran, it read from MySQL, and the answer came back. Delete the test file afterwards, because it contains a password.

**Command:**
```bash
rm /var/www/example.com/dbtest.php
```

## Step 9: HTTPS with Let's Encrypt (optional)

This only works once a real domain points at your server. Certbot gets a free certificate and updates the virtual host to serve HTTPS and redirect HTTP to it.

**Command:**
```bash
sudo apt install certbot python3-certbot-apache -y
sudo certbot --apache -d example.com -d www.example.com
sudo certbot renew --dry-run
```

If your site sits behind Cloudflare or a similar proxy, the proxy can handle HTTPS instead and you can skip this step.

## Security checklist

- SSH is allowed only from your IP at the cloud firewall
- Port 3306 is not reachable from outside (`ss -tlnp | grep 3306` should show `127.0.0.1`)
- The application connects as `appuser`, never as MySQL root
- No `info.php` or test scripts are left in the web root
- Only one of `mod_php` or `php-fpm` is running
- `unattended-upgrades` is enabled so security patches keep coming in
- Old copies of sites and backups are not kept inside the web root, where anyone can download them

## Useful commands

| What | Command |
|---|---|
| Apache status | `systemctl status apache2` |
| Test Apache config | `sudo apache2ctl configtest` |
| Apache error log | `sudo tail -f /var/log/apache2/error.log` |
| List loaded Apache modules | `apache2ctl -M` |
| MySQL shell as root | `sudo mysql` |
| PHP version and modules | `php -v` and `php -m` |
| What is listening on which port | `sudo ss -tulpn` |
