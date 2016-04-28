1. # Vista Lógica

1. 1. ## Game

En esta sección se realizará una breve descripción de las clases e interfaces involucradas para implementar los juegos en el motor.

En primer lugar se especificará la estructura general de los juegos, y en un segundo lugar se añadirá una descripción más detallada de las clases que vayan siendo mencionadas.

### Descripción del modelo

El motor de juegos cuenta con una interfaz **Game** que define los métodos:

* start()
* play()
* isFinished()
* getDescription()
* getName()

Además se cuenta con una clase abstracta llamada **AbstractGame** que implementa la interfaz mencionada y que todo juego agregado al motor deberá extender. En el constructor de AbstractGame se deberá pasar por parámetro el nombre del juego y un mensaje para mostrarle al jugador una vez que el mismo finalice.

El método start() realizará una inicialización de un map llamado knownActions que registrará todas las acciones que realiza el juego, cada una asociada al método que la implementa. Así la key del map será una **Action** y su valor un **ActionFunction**.

El método play() recibe un parámetro **Command** que indicará al Game qué Action debe realizar y los argumentos que la misma debe recibir. Primero realizará una verificación para comprobar que el juego pueda resolver la Action pedida, y en caso de que no pueda hacerlo devolverá un mensaje de error para mostrarle al jugador. En caso contrario, ejecutará el método que haya sido asociado a la Action y le pasará los siguientes parámetros: itemName y argument. También comprobará que el juego no haya terminado, lo cual se realizará a través del método isFinished(), que mencionamos previamente. En caso de que el juego se encuentre finalizado devolverá el mensaje de final de juego, recibido en el constructor.

Finalmente, la clase AbstractGame cuenta con dos métodos abstractos llamados doStart() y registerKnownActions() que cada juego que extienda de ella deberá implementar. Ambos serán llamados en el método start().

El método registerKnownActions() realizará simplemente la carga del map knownActions, estableciendo una relación entre cada Action y su ActionFunction. Mientras que el método doStart() creará el estado inicial del juego. Por ejemplo en el caso del juego Open Door, construirá la habitación y al personaje del juego.

Se cuenta también con otra clase abstracta llamada AbstractGameWithStage que extiende de AbstractGame. Dicha clase incorpora además la posibilidad de tener un escenario en el juego, contando con un objeto del tipo Stage, que será creado en el método doStart(). A la vez registrará la acción "look around" en sus acciones conocidas, asociándola al método lookAround().

### Otras clases relacionadas

En este apartado, describiremos con más profundidad las clases relacionadas con AbstractGame y Game.

**Command:**

Command es una clase que se utiliza para indicarle al juego qué acción debe realizar y sobre qué item (o conjunto de items) debe operar. El constructor de Command admite distintas variantes:

Puede indicársele únicamente la Action, si el comando ingresado por el usuario no admite parámetros. Por ejemplo si el jugador quiere realizar el comando "look around", el Command creado no tendrá ningún tipo de parámetro.

Puede indicársele una Action y un itemName, donde la Action será la acción a realizar y el itemName representa el objeto sobre el cual el usuario quiere operar. Por ejemplo si el jugador escribió "take wolf", la acción a realizar será "take" mientras que el itemName será "wolf".

Puede indicársele una Action, un itemName y un argument. El parámetro argument se utiliza cuando un comando opera sobre más de un item. Por ejemplo en el juego de las Torres de Hanoi cuando se ingresa "move top 1 2" (indicando que se quiere mover el disco superior de la torre uno a la torre dos), el itemName sería "1" mientras que el argument sería "2".

Además cuenta con métodos para controlar si un Action es una systemAction. Se consideran systemAction a las acciones _HELP y _EXIT.

**Action:**

Action es un enum que contiene los nombres de las acciones de todos los juegos. Por lo tanto cuando un juego ingresa en su map de knownActions una Action, lo que está haciendo es indicar su nombre. Mediante ese nombre es que luego se podrá hacer la interpretación, y posterior traducción, del comando ingresado por el jugador a objetos Command del juego. Esta operación se realiza en la clase CommandInterpreter.

**ActionFunction:**

ActionFunction es una FunctionalInterface que tiene un único método: execute(). Este método recibe un itemName y un argument. El execute() terminará ejecutando el método que el juego haya asociado para resolver una determinada Action.

**Item:**

Los objetos de la clase Item modelan los distintos elementos con los que cuenta cada juego. Todos los items que se vayan agregando en los juegos deberán extender de la clase Item. Así por ejemplo, los items del juego de las Torres de Hanoi podrían ser objetos de la clase Disk. Item cuenta con un atributo "name" que representa el nombre identificatorio del item y un atributo "descripcion" que contiene justamente una descripción del mismo (tamaño, características, etc).

**Character:**

La clase Character se utiliza en los juegos que, como el FetchQuest, cuentan con un personaje que debe ir realizando distintas acciones para poder avanzar y, eventualmente, ganar. Cuenta con un objeto de la clase Inventory, que se detalla a continuación.

**Inventory:**

Es una clase utilizada para almacenar los objetos con los que cuenta un determinado personaje. Así se podrá agregar un Item al Inventory del Character, obtener la cantidad de objetos que éste posee, o consultar si el personaje cuenta con un Item determinado. Esto es útil en juegos como el FetchQuest donde el personaje debe contar con un determinado objeto (stick) para poder ganar. Para saber si el jugador terminó el juego simplemente consultará al Inventory del personaje y verá si este contiene un “stick”.

**Stage:**

Es una clase que se utiliza en los juegos que cuentan con un escenario con el cual el jugador puede interactuar. A un Stage se lo puede examinar mediante el método lookAround (para que el jugador pueda conocer los items presentes en el escenario), se le pueden agregar items mediante el método addItem() o se pueden tomar items de él mediante el método pickItem().

**State:**

Es un enum utilizado que contiene los posibles de un Item (por ejemplo, en el juego OpenDoor una Door podrá tener los estados OPEN, CLOSED, LOCKED, UNLOCKED).

**CommandInterpreter:**

Es una clase utilizada para traducir los comandos (strings) ingresados por el Cliente a objetos del tipo Command del dominio de los juegos.

El CommandInterpreter contará con una lista de juegos registrados, a la cual se podrán añadir más, que son los juegos que conoce y sabe interpretar.

Cuando recibe un gameCommand (que es el string ingresado por el Cliente) se fijará si alguno de sus juegos tiene una Action registrada que sepa resolverlo..

En caso de que no encuentre ninguno, devolverá una UNKNOWN_ACTION. En caso contrario, validará si se trata de una systemAction (es decir, la acción EXIT o la acción HELP), devolviendo un Command con esa Action. Si no lo es, obtendrá el itemName y los arguments ingresados y devolverá un nuevo Command con estos parámetros.

### Pasos a seguir para agregar un nuevo juego

En esta sección se describe en forma detallada cómo debe realizarse la adhesión de un nuevo juego al motor de juegos.

Pasos para añadir un nuevo juego:

1. Extender la nueva clase de AbstractGame.

1. Implementar en la nueva clase el método doStart() que inicialice el juego y lo deje en un estado apto para que el jugador pueda comenzar a jugar.

1. Añadir en el enum Action las acciones que el nuevo juego va a soportar.

1. Implementar el método registerKnownActions() para añadir a this.knownActions las acciones que soporta el juego y los métodos que van a realizar cada una.

1. Implementar los métodos que resuelven las Action.

1. Añadir en el GameEnum un enumerado del juego nuevo, con su nombre y una instancia del mismo.

## Red

Servidor ofrece la posibilidad de jugar diversos juegos como el Fetch Quest, Open Door, Open Door 2, Torres de Hanoi, Wolf Sheep and Cabbage, Objeto Maldito y Busqueda del Tesoro. En el se pueden conectar varios clientes y que cada uno tenga la posibilidad de jugar algún juego desde un Puerto especifico.  Los clientes podrán realizar diferentes comandos como Look Around, Pick, Open, Examine, Cross dependiendo el Juego en el que estén. En caso de que el usuario ingrese un comando incorrecto, el Servidor le informara de que el comando es desconocido. Por otro lado los Clientes también podrán hacer Help para informarse de los comandos posibles que pueden realizar y Exit en caso de que el cliente desee retirarse del juego.

# Vista de Procesos

El servidor tiene varios puertos, en donde cada uno tiene un Juego. Para que pueda escuchar, y ofrecer servicios a varios clientes al mismo tiempo, se implemento con varios threads. Esta el thread principal, que es el que atiende al usuario, y puede realizar acciones como load [game] y exit. Luego hay otro thread en el cual se deja al servidor “escuchando” pedidos de conexión. Si un Cliente desea conectarse, este deberá seleccionar desde donde y cual es el puerto. El Servidor recibirá el pedido de conexión y creara un nuevo thread especifico para dicho Cliente en ese puerto, pudiendo así establecerse la conexión y  darle el servicio del juego que esta cargado en dicho puerto.
# Vista de Componentes

# Vista de Despliegue
Desde la parte de la vista de despliegue, podemos hacer referencia a la arquitectura del proyecto que utilizamos para llevar a cabo el Tp1.

**_proyecto:_**
En primera instancia dividimos nuestro proyecto en lo que es código de desarrollo, carpeta llamada src, y tests, llamada test.

**_src:_**
En la parte src, tenemos la siguiente rama de subcarpetas: main, java, ar, fiuba, tdd, tp.
Una vez allí podemos observar que tenemos dos paquetes: "games" y "red".

**_games:_**
Como bien lo indica cada nombre de ambas carpetas, en games tenemos todo lo que tiene que ver con el juego en sí; en otras palabras, los juegos separados cada uno con sus respectivas carpetas, mas las clases extras que cada juego requiera.

**_red:_**
En la carpeta de red tenemos dos sub-carpetas; una de cliente y otra de servidor. En la carpeta cliente se encuentra la clase Cliente que es la que tiene la responsabilidad de interactuar con los jugadores. Las instrucciones que ingrese cada jugador, las toma el cliente y la manda al servidor al cual se encuentra conectado. Además de las sub-carpetas recién mencionadas, tenemos los "main" cliente servidor, el cual le da paso a la ejecución de cada uno. 

**_test:_**
En la parte de los test, se hace una secuencia de directorios similar a src: java, ar, fiuba, tdd, tp; que desde tp se despliegan dos carpetas al igual que en el caso anterior: games y red.
En estas dos carpetas nos vamos a encontrar con tests unitarios de cada juego, en la carpeta games, y test de un interprete de comandos en la carpeta de red.

# Vista de Escenarios