# GPS Tracker (Laravel 13 + PHP 8.5 + MySQL 8)

Plataforma de código abierto para la gestión para dispositivos GPS desarrollada utilizando Laravel 13, PHP 8.5 y MySQL 8. Esta solución integral de rastreo GPS está diseñada para ofrecer un rendimiento robusto y una interfaz de usuario intuitiva, adecuada tanto para usuarios individuales como para empresas que necesitan gestionar múltiples dispositivos de rastreo. Esta plataforma está pensada como una posible alternativa sencilla a [Traccar](https://github.com/traccar/traccar).

### Dispositivos Soportados

* **Sinotrack**: Confirmados los modelos ST-90X mediante el protocolo Sinotrack.
* **Coban**: Confirmado el modelo TK303G mediante el protocolo GP103.
* **Teltonika**: Por TCP mediante el protocolo Teltonika.
* **Concox** y **JimiLab**: Confirmado el modelo JM-LL01 mediante el protocolo GT06.
* **Queclink**: Confirmado el modelo GV500MA mediante el protocolo Queclink.
* **OsmAnd**: Mediante el protocolo HTTP OsmAnd.

### Requisitos

- PHP 8.2 o superior (bcmath bz2 intl mbstring opcache pdo_mysql pcntl redis sockets xsl zip)
- MySQL 8.0.12 o superior
- Redis

### Demo

Puedes probar la versión de demostración en https://tracker-demo.lito.com.es/

### Documentación

* [Instalación Local]([ES]-Instalación-Local)
* [Instalación vía Docker]([ES]-Instalación-vía-Docker)
* [Configuración Inicial]([ES]-Configuración-Inicial)
* [Comandos vía Consola]([ES]-Comandos-vía-Consola)
* [API]([ES]-API)
* [Aplicaciones Móvil]([ES]-Aplicaciones-Móvil)
* [Configuración de Dispositivos Sinotrack vía SMS]([ES]-Configuración-de-Dispositivos-Sinotrack-vía-SMS)