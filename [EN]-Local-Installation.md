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

4. Edit the `.env` file and fill in the necessary variables.

```bash
vi .env
```

5. Generate the Laravel Key

```bash
php artisan key:generate
```

6. Launch the deploy

```bash
./composer deploy
```

7. Fill Timezones GeoJSON.

```bash
php artisan timezone:geojson
```

8. Configure the cron job for the user related to the project:

```
* * * * * cd /var/www/tracker.domain.com && install -d storage/logs/artisan/$(date +"\%Y/\%m/\%d") && /usr/bin/php artisan schedule:run >> storage/logs/artisan/$(date +"\%Y/\%m/\%d")/schedule-run.log 2>&1
```

9. Create the main user.

```bash
php artisan user:create --email=user@domain.com --name=Admin --password=StrongPassword2 --enabled --admin
```

10. Configure the web server `DocumentRoot` to `/var/www/project/public`.

11. Profit!

### Upgrade

Updating the platform can be done in a simple way with the `./composer deploy` command executed by the user who manages that project (usually `www-data`).