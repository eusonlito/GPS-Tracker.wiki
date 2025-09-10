### Install

All commands should be executed by the user who manages that project (usually www-data).

1. Create the MySQL database.

2. Clone the repository.

```bash
git clone https://github.com/eusonlito/GPS-Tracker.git tracker

cd tracker
```

3. Launch the setup

```bash
./composer setup
```

4. Create the database and user

```bash
mysql

CREATE DATABASE `gpstracker` character set UTF8mb4 collate utf8mb4_bin;
CREATE USER 'gpstracker'@'localhost' IDENTIFIED BY 'StrongPassword!';
GRANT ALL PRIVILEGES ON gpstracker.* TO 'gpstracker'@'localhost';
```

5. Create the Apache config.

```
<VirtualHost *:80>
        ServerName tracker.domain.com

        Redirect permanent / https://tracker.domain.com/

        ErrorLog /var/log/apache2/tracker.domain.com-error.log
        CustomLog /var/log/apache2/tracker.domain.com-access.log combined
</VirtualHost>

<VirtualHost *:443> 
        ServerName tracker.domain.com

        DocumentRoot /var/www/tracker.domain.com/httpdocs/public

        <FilesMatch \.php$>
                SetHandler "proxy:unix:/var/run/php/php8.4-fpm.sock|fcgi://localhost"
        </FilesMatch>

        ErrorLog /var/log/apache2/tracker.domain.com-error.log
        CustomLog /var/log/apache2/tracker.domain.com-access.log combined

        SSLEngine on
        SSLCertificateFile /etc/letsencrypt/live/tracker.domain.com/fullchain.pem
        SSLCertificateKeyFile /etc/letsencrypt/live/tracker.domain.com/privkey.pem
</VirtualHost>
```

6. Edit the `.env` file and fill in the necessary variables.

```bash
vi .env
```

7. Generate the Laravel Key

```bash
php artisan key:generate
```

8. Launch the deploy

```bash
./composer deploy
```

9. Fill Timezones GeoJSON.

```bash
php artisan timezone:geojson
```

10. Configure the cron job for the user related to the project:

```
* * * * * cd /var/www/tracker.domain.com && install -d storage/logs/artisan/$(date +"\%Y/\%m/\%d") && /usr/bin/php artisan schedule:run >> storage/logs/artisan/$(date +"\%Y/\%m/\%d")/schedule-run.log 2>&1
```

11. Create the main user.

```bash
php artisan user:create --email=user@domain.com --name=Admin --password=StrongPassword2 --enabled --admin
```

12. Configure the web server `DocumentRoot` to `/var/www/project/public`.

13. Profit!

### Upgrade

Updating the platform can be done in a simple way with the `./composer deploy` command executed by the user who manages that project (usually `www-data`).