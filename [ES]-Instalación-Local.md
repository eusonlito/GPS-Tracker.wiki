1. Creamos la base de datos en MySQL.

2. Clonamos el repositorio.

```bash
git clone https://github.com/eusonlito/GPS-Tracker.git tracker

cd tracker
```

3. Lanza la instalación

```bash
./composer setup
```

4. Edita el fichero `.env` y rellena las variables necesarias.

```bash
vi .env
```

5. Lanza el despliegue

```bash
./composer deploy
```

6. Generamos los GeoJSON para los Timezones.

```bash
php artisan timezone:geojson
```

7. Configuramos la tarea cron para el usuario relacionado con el proyecto:

```
* * * * * cd /var/www/tracker.domain.com && install -d storage/logs/artisan/$(date +"\%Y-\%m-\%d") && /usr/bin/php artisan schedule:run >> storage/logs/artisan/$(date +"\%Y-\%m-\%d")/schedule-run.log 2>&1
```

8. Creamos el usuario principal.

```bash
php artisan user:create --email=user@domain.com --name=Admin --password=StrongPassword2 --enabled --admin
```

9. Configuramos el `DocumentRoot` del servidor web para apuntar a `/var/www/project/public`.

10. Profit!

### Actualización

La actualización de la plataforma se puede realizar de manera sencilla con el comando `./composer deploy` ejecutado por el usuario que gestiona ese projecto (normalmente `www-data`).