### Install

All commands should be executed by the user who manages that project (usually www-data).

1. Create the database. MySQL 8.0.12 or higher is required. MariaDB not supported.

```bash
CREATE DATABASE `tracker` character set UTF8mb4 collate utf8mb4_bin;
CREATE USER 'tracker'@'localhost' IDENTIFIED BY RANDOM PASSWORD;
GRANT ALL PRIVILEGES ON tracker.* TO 'tracker'@'localhost';
```

2. Clone the repository.

```bash
install -d /var/www/tracker.domain.com/{httpdocs,logs}

cd /var/www/tracker.domain.com/httpdocs

git clone https://github.com/eusonlito/GPS-Tracker.git .
```

3. Launch the setup

```bash
./composer setup
```

4. Create the Apache config.

```
<VirtualHost *:80>
    ServerName tracker.domain.com
    ServerAlias www.tracker.domain.com

    Redirect permanent / https://tracker.domain.com/

    ErrorLog /var/www/tracker.domain.com/logs/tracker.domain.com-error.log
    CustomLog /var/www/tracker.domain.com/logs/tracker.domain.com-access.log combined
</VirtualHost>

<VirtualHost *:443>
    Protocols h2 http/1.1

    ServerName tracker.domain.com
    ServerAlias www.tracker.domain.com

    DocumentRoot /var/www/tracker.domain.com/httpdocs/public

    <Directory /var/www/tracker.domain.com/httpdocs/public>
        Options -Indexes +FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    <FilesMatch \.php$>
        SetHandler "proxy:unix:/var/run/php/php8.4-fpm.sock|fcgi://localhost"
    </FilesMatch>

    Header always set Strict-Transport-Security "max-age=31536000"
    Header always set X-Content-Type-Options "nosniff"
    Header always set X-Frame-Options "SAMEORIGIN"
    Header always set Referrer-Policy "no-referrer-when-downgrade"

    <LocationMatch "\.(?:css|js|png|jpe?g|gif|webp|svg|ico|woff2?)$">
        Header set Cache-Control "public, max-age=31536000, immutable"
    </LocationMatch>

    ErrorLog /var/www/tracker.domain.com/logs/tracker.domain.com-error.log
    CustomLog /var/www/tracker.domain.com/logs/tracker.domain.com-access.log combined

    SSLEngine on
    SSLCertificateFile /etc/letsencrypt/live/tracker.domain.com/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/tracker.domain.com/privkey.pem
</VirtualHost>
```

5. Edit the `.env` file and fill in the necessary variables.

```bash
vi .env
```

6. Generate the Laravel Key

```bash
php artisan key:generate
```

7. Launch the deploy

```bash
./composer deploy
```

8. Fill Timezones GeoJSON.

```bash
php artisan timezone:geojson
```

9. Configure the cron job for the user related to the project:

```
* * * * * cd /var/www/tracker.domain.com/httpdocs && install -d storage/logs/artisan/$(date +"\%Y/\%m/\%d") && /usr/bin/php artisan schedule:run >> storage/logs/artisan/$(date +"\%Y/\%m/\%d")/schedule-run.log 2>&1
```

10. Create the main user.

```bash
php artisan user:create --email=user@domain.com --name=Admin --password=StrongPassword2 --enabled --admin
```

11. Profit!

### Upgrade

Updating the platform can be done in a simple way with the `./composer deploy` command executed by the user who manages that project (usually `www-data`).