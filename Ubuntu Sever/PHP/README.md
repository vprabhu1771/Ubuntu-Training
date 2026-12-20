## 1. Update Your Server

Always refresh your local package index before installing new software:
```bash
sudo apt update
```

## 2. Install PHP (Choose Your Setup)

For Apache (Standard LAMP stack). Installs PHP alongside the Apache module so Apache can process PHP files natively:
```bash
sudo apt install php libapache2-mod-php -y
```

Restart Apache to load the new module:
```bash
sudo systemctl restart apache2
```

## For Nginx (LEMP stack). Nginx requires PHP-FPM (FastCGI Process Manager) to handle PHP requests:
```bash
sudo apt install php-fpm -y
```

For Command-Line Only (CLI). If you are running background scripts or frameworks without a web server:
```bash
sudo apt install php-cli -y
```

## 3. Install Common Extensions
Most modern PHP applications (like WordPress or Laravel) require additional extensions to handle databases, images, and APIs. Install the most common ones together:
```bash
sudo apt install php-mysql php-curl php-gd php-mbstring php-xml php-zip -y
```
(Note: If you use PostgreSQL instead of MySQL, swap php-mysql for php-pgsql.)

## 4. Verify the Installation
Check the active PHP version to confirm everything installed properly:
```bash
php -v
```

To see all currently active PHP modules, run:
```bash
php -m
```

## Installing a Specific or Newer PHP Version (Optional)
Ubuntu's default repositories include a stable, tested version of PHP (such as PHP 8.3 on Ubuntu 24.04). If your application requires a newer release (like PHP 8.4 or 8.5) or an older legacy version, add the widely used Ondřej Surý PHP PPA:
```bash
sudo apt install software-properties-common -y
sudo add-apt-repository ppa:ondrej/php -y
sudo apt update
```

Then, install your target version explicitly (for example, PHP 8.5):
```bash
sudo apt install php8.5 php8.5-fpm php8.5-mysql -y
```
