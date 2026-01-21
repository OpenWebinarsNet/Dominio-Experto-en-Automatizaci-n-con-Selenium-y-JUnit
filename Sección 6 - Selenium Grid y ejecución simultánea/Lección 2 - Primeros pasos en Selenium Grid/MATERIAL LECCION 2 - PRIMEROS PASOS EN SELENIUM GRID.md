**Comandos de ejecución para Selenium GRID**

**Selenium Grid - HUB:**
 - Nos permite instanciar un "manager" de nodos. Será el encargado de repartir las cargas/peticiones que lleguen cuando se desee ejecutar una prueba. Él conoce qué nodos están disponibles y qué navegadores poseen cada uno de ellos.

```bash
$ java -jar selenium-server-4.35.0.jar hub
```

**Selenium Grid - NODES:**
- Provee sus recursos (navegadores) al servicio del HUB para aceptar solicitudes y ejecutar los navegadores que se le soliciten.
- A diferencia del HUB, que podemos instanciar en el dispositivo que deseemos, para los Nodos debemos informar de la ubicación del HUB a través de los parámetros "publish-events" y "subscribe-events", donde indicamos IP y PUERTO al que debemos conectarnos. El último parámetro (en este caso: 5556) indica en qué puerto ponemos a escuchar el Nodo. Si deseamos disponer más de un Nodo en la misma máquina, deberemos cambiar el puerto por cada instancia que abramos.

```bash
$ java -jar selenium-server-4.35.0.jar node --detect-drivers true --publish-events tcp://localhost:4442 --subscribe-events tcp://localhost:4443 --port 5556
```