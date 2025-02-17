### Instalación

Recuerda ejecutar todos los comandos como el usuario que gestiona el projecto web (normalmente `www-data`).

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

5. Generamos la Key de Laravel

```bash
php artisan key:generate
```

6. Lanza el despliegue

```bash
./composer deploy
```

7. Generamos los GeoJSON para los Timezones.

```bash
php artisan timezone:geojson
```

8. Configuramos la tarea cron para el usuario relacionado con el proyecto:

```
* * * * * cd /var/www/tracker.domain.com && install -d storage/logs/artisan/$(date +"\%Y-\%m-\%d") && /usr/bin/php artisan schedule:run >> storage/logs/artisan/$(date +"\%Y-\%m-\%d")/schedule-run.log 2>&1
```

9. Creamos el usuario principal.

```bash
php artisan user:create --email=user@domain.com --name=Admin --password=StrongPassword2 --enabled --admin
```

10. Configuramos el `DocumentRoot` del servidor web para apuntar a `/var/www/project/public`.

11. Profit!

### Actualización

La actualización de la plataforma se puede realizar de manera sencilla con el comando `./composer deploy` ejecutado por el usuario que gestiona ese projecto (normalmente `www-data`).