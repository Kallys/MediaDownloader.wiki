# How to install

## 1. Get sources
You can get latest release (stable) or latest commit (unstable).

### 1.1. Getting latest release
1. Go on [Releases](https://github.com/Kallys/MediaDownloader/releases) page and download source code ([latest release](https://github.com/Kallys/MediaDownloader/releases/latest))
2. Extract downloaded file to your web root folder (ex: /var/www)

### 1.2. Getting latest commit
Git clone this repo onto your web root folder (ex: /var/www)
```bash
cd /var/www
git clone https://github.com/Kallys/MediaDownloader.git
```

## 2. Install dependencies
Use composer to install dependencies inside sources folder
```
cd /var/www/MediaDownloader
composer install
```

## 3. Check permissions
Everything must be readable for your web user.
Following folders must be writeable for your web user:
* temp/
* resources/databases/
* resources/logs/
* resources/sessions/
* public/downloads/

```bash
cd /var/www/MediaDownloader
chgrp -R www-data .
chmod -R g+r .
find -type d -exec chmod g+x {} \;
chmod g+w temp/ resources/databases/ resources/logs/ resources/sessions/ public/downloads/
```

## 4. Setup your web server
If your web server configuration is not detailed below, feel free to adapt and complete this wiki page.

**Note:** point web root to `MediaDownloader/public` folder.

### 4.1. Apache 2.4 configuration as subfolder
1. Create new file `/etc/apache/conf-available/mediadownloader.conf` and insert the following content:
```
Alias /md /var/www/MediaDownloader/public

<Directory /var/www/MediaDownloader/public>
	AllowOverride all
	Require all granted
</Directory>
``` 
2. Enable configuration and reload apache configuration
```bash
sudo a2enconf mediadownloader.conf
sudo service apache2 reload
```
## 5. Adjust .htaccess file
Depending on your web server setup, you may need to adjust `public/.htaccess` file to your configuration.

### 5.1. Installation in subfolder
If you choose to install MediaDownloader in a subfolder (ex: example.org/md/), adjust the RewriteBase rule in the `public/.htaccess` file as follow:

`RewriteBase /md/`

### 5.1. Installation in subdomain
If you choose to install MediaDownloader in a subdomain (ex: md.example.org), adjust the RewriteBase rule in the `public/.htaccess` file as follow:

`RewriteBase /`

## 6. Launch web installer
Open your root URL page (ex: http://localhost/md/) in a web browser and follow web installation!