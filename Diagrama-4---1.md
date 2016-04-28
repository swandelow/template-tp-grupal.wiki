# Vista Lógica

## Diagrama de Clases: _games_

![](https://github.com/swandelow/template-tp-grupal/blob/develop/docs/diagrama_de_clases_juegos.png)

## Diagrama de Clases: _red_

![](https://github.com/swandelow/template-tp-grupal/blob/develop/docs/diagrama_de_clases_cliente_servidor.png)

## Diagrama de Secuencia: _red_

![](https://github.com/swandelow/template-tp-grupal/blob/develop/docs/diagrama_de_secuencia_cliente_servidor.png)

## Descripción

El servidor ofrece la posibilidad de jugar diversos juegos: _Fetch Quest_, _Open Door_, _Open Door 2_, _Torres de Hanoi_, _Wolf Sheep and Cabbage_, _Objeto Maldito_ y _Búsqueda del Tesoro_.
En dicho servidor se pueden conectar varios clientes y cada uno tiene la posibilidad de jugar a cualquier juego de los mencionados anteriormente, desde un Puerto especifico. El cliente debe ingresar a que puerto conectarse previamente, a lo que el servidor le dará una bienvenida, indicándole que numero de usuario es y que juego jugará.
Una vez que los clientes estén conectados al servidor, podrán realizar una serie diversa de comandos, como por ejemplo Look Around, Pick, Open, Examine, Cross, dependiendo el Juego en el que estén. En caso de que el usuario ingrese un comando incorrecto, el Servidor le informará que el comando es desconocido. Por otro lado los Clientes también podrán hacer _Help_ para informarse de los comandos posibles que pueden realizar y _Exit_ en caso de que el cliente desee retirarse del juego.
La conexión finalizará desde el cliente, si el mismo ingresa exit, como se mencionó anteriormente, o cuando el jugador gana el juego. Desde el lado del servidor, se puede terminar el juego, si es que el mismo se cae.

# Vista de Procesos

El servidor tiene varios puertos, en donde cada uno tiene un Juego. Para que pueda escuchar, y ofrecer servicios a varios clientes al mismo tiempo, se implemento con varios threads. Esta el thread principal, que es el que atiende al usuario, y puede realizar acciones como load game [game] y exit. Luego hay otro thread en el cual se deja al servidor “escuchando” pedidos de conexión. Si un Cliente desea conectarse, este deberá seleccionar desde donde y cual es el puerto. El Servidor recibirá el pedido de conexión y creara un nuevo thread especifico para dicho Cliente en ese puerto, pudiendo así establecerse la conexión y  darle el servicio del juego que esta cargado en dicho puerto.

# Vista de Despliegue

## Diagrama de Componentes
![](https://github.com/swandelow/template-tp-grupal/blob/develop/docs/diagrama_de_paquetes.png)

## Descripción

Desde la parte de la vista de despliegue, podemos hacer referencia a la arquitectura del proyecto que utilizamos para llevar a cabo el Tp1.

**_proyecto:_**
En primera instancia dividimos nuestro proyecto en lo que es código de desarrollo (carpeta llamada src) y tests (carpeta llamada test).

**_src:_**
En _src_ nos encontramos la siguiente rama de subcarpetas: _main_, _java_, _ar_, _fiuba_, _tdd_, _tp_.
Una vez allí podemos observar que las ramas se dividen en dos paquetes: _games_ y _red_

**_games:_**
Como bien lo indica cada nombre de ambos paquetes, en games tenemos todo lo que tiene que ver con el juego en sí; en otras palabras, cada juego tiene su respectivo paquete, donde en cada uno de ellos se centra toda la funcionalidad de cada juego. Además de los paquetes mencionados, podemos encontrarnos con otros paquetes: _creation_ (alberga todos los juegos disponibles del sistema, junto con la creación de los mismos), _exceptions_ e _items_ (todos los items disponibles que utilizan los juegos)

**_red:_**
El paquete red centra la funcionalidad de conexión, comunicación e interacción entre el cliente y el servidor. Aquí tenemos dos sub-paquetes; una de _cliente_ y otra de _servidor_. En la carpeta cliente se encuentra la clase Cliente que es la que tiene la responsabilidad de interactuar con los jugadores; las instrucciones que ingrese cada jugador, las toma el cliente y la manda al servidor al cual se encuentra conectado. En el paquete _servidor_ tenemos la funcionalidad de recibir lo que el cliente mandó, procesarlo, mandarle dicha petición al juego y por último enviarle al cliente la respuesta que nos dió el juego. Es importante remarcar que aquí, en el _servidor_, es donde se realiza la interacción de manera abstracta y genérica con el juego, independientemente del juego en sí.

**_test:_**
En la parte de los test, se hace una secuencia de directorios similar a _src_: _java_, _ar_, _fiuba_, _tdd_, _tp_; que desde _tp_ se despliegan dos carpetas al igual que en el caso anterior: _games_ y _red_.
En estas dos carpetas nos vamos a encontrar con tests unitarios de cada juego y de red, dependiendo del paquete.

# Vista de Física
* El sistema se compone de un servidor y los clientes que se quieren conectar al mismo.
* El servidor soporta tener varios puertos distintos escuchando.
* El cliente interacciona con el servidor con una conexión establecida con el protocolo TCP/IP.
* Una vez que el servidor recibe una instrucción de algún cliente, se conecta con el juego para que el mismo atienda las peticiones del cliente.
* Los juegos son parte del sistema, y están guardados en un componente específico dentro del mismo.

# Vista de Escenarios

## Diagrama de Casos de Uso

![](https://github.com/swandelow/template-tp-grupal/blob/develop/docs/diagrama_de_casos_de_uso.png)

## Descripción

En primera instancia realizamos un reconocimiento de actores: _Server_, _Server Admin_ y _Player_.

**_Server:_** Actor que da soporte al sistema, interactuando de manera continua entre los distintos juegos y los distintos clientes que están participando en dichos juegos.

**_Server Admin:_** Actor que tiene la responsabilidad de controlar el servidor del sistema.

1. _**Load games:**_ El _Server Admin_ inicializa todo el sistema levantando el _Server_ y eligiendo un solo juego a cargarse por cada puerto que el mismo escuche.

1. _**Exit:**_ El _Server Admin_ puede realizar una suspensión del servicio de todos los juegos, en el momento que lo desee, dando de baja al _Server_.

**_Player:_** Actor que ejecuta los juegos.

1. **_Enter in Game:_** Cada _Player_ puede conectarse al _Server_ en un puerto en particular, cuando lo desee. De esta manera se inicia el juego de dicho puerto, para ese _Player_.

1. **_Play Game:_** El _Player_ interactua con los distintos comandos del juego correspondiente hasta ganar el juego.

1. **_Help:_** El _Player_ tiene la funcionalidad disponible de ejecutar Help, al cual el sistema le va a listar todos los comandos disponibles para poder seguir jugando.

1. **_Exit:_** El _Player_ tiene la posibilidad de salir del juego en el momento que así lo desee. Cuando este escenario se da, el sistema informa que el juego se terminó y que el _Player_ se desconectó del servidor.