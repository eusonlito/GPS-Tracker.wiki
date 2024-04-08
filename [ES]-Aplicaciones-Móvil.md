### Alta de Dispositivo en la Plataforma

1. En la Plataforma `Servidores` > `Crear` da de alta un servidor en el puerto que desees para el protocolo OsmAnd.
2. En la Plataforma `Vehículos` > `Crear` da de alta un vehículo.
3. En la Plataforma `Dispositivos` > `Crear` da de alta un dispositivo asociado al vehículo anterior. En `Número de Serie` puedes indicar lo que quieras, y ese valor lo necesitarás para la APP.

### Traccar Móvil

Puedes usar la aplicación oficial de Traccar como cliente mediante el protocolo OsmAnd.

4. Instala la aplicación [Android](https://play.google.com/store/apps/details?id=org.traccar.client&hl=es_419&gl=US) o [iOS](https://apps.apple.com/es/app/traccar-client/id843156974).
5. En `Identificador de Dispositivo` escribe el mismo valor que has indicado en `Número de Serie` de la Plataforma.
6. En `URL del Servidor` indica la URL de tu servidor junto con el puerto seleccionado con formato: `http://DOMINIO:PUERTO`
7. Puedes configurar la `Frecuencia de Rastreo` según necesites. Lo normal en los dispositivos GPS son 10 segundos.
8. Inicia el servicio, y si todo está correctamente ya deberías empezar a recibir localizaciones desde la APP.

### GPSLogger

4. Instala la aplicación nativa de Android. Puedes descargar el `apk` desde [Github](https://github.com/mendhak/gpslogger/releases) en el apartado de `Assets. Necesitas instalarla manualmente.
5. En el ménú > `Custom URL` activa la opción de `Log to custom URL`.
6. En `URL` indica la URL de tu servidor junto con el puerto seleccionado con formato: `http://DOMINIO:PUERTO?lat=%LAT&lon=%LON&timestamp=%TIMESTAMP&speed=%SPD&direction=%DIR&hdop=1&id={ID}&maker=gpslogger` donde `{ID}` el mismo valor que has indicado en `Número de Serie` de la Plataforma.
8. Pulsando `Start Logging`, y si todo está correcto ya deberías empezar a recibir localizaciones desde la APP.
