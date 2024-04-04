1. Por defecto se crea un servidor para el protocolo `H02` (Sinotrack) en el puerto `8091`. Si lo deseas puedes personalizar esta configuración en `Servidores` > `Lista`.
2. En `Servidores` > `Estado` Seleccionamos el servidor que acabamos de crear y pulsamos el botón de `Iniciar/Reiniciar`.
3. Se servidor debería aparecer iniciado en el listado superior de `Servidores` > `Estado`.
4. Si el servidor no se inicia, podemos revisar los logs generados en la carpeta `laravel` del menú `Servidores` > `Logs`.
5. Ahora podemos crear un vehículo en `Vehículos` > `Crear`. Rellenamos los campos necesarios y lo guardamos.
6. Una vez disponemos de vehículo vamos a crear un dispositivo desde `Dispositivos` > `Lista` > `Crear`. Es importante indicar correctamente el `Número de Serie` ya que es el identificador que enviará el dispositivo al servidor y con el que podrá ser reconocido. Le asociamos el vehículo que acabamos de crear y guardamos.
7. A partir de aquí sólo queda esperar a recibir las primeras conexiones desde el dispositivo para generar los primeros viajes.
8. Para configurar la conexión a nuestro servidor un dipositivo Sinotrack sigue los pasos indicados a continuación.
9. Si tienes problemas para recibir la conexión desde el dispositivo puedes ir a `Servidores` > `Lista` > `Editar` y activar el modo debug. Una vez guardado el cambio recuerda reiniciar el servidor en `Servidores` > `Estado`.