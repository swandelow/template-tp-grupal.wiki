Para implementar el Temple Quest se deberá crear una clase que extienda de AbstractGame.
En esta clase se implementaran los métodos doStart() para crear los objectos del juego, y registrar las acciones soportadas con sus métodos que harán el manejo de dicha acción,  mediante registerKnownActions().

Por otro lado, podremos reutilizar el comportamiento de los juegos ya implementados. 
Interfaces como Talking, Openable y Collectible facilitan el poder definir comportamiento a los objetos y personajes del nuevo juego.

Las habitaciones seran del tipo Stage y contaremos con un Character.

Para la primer habitación tenemos la clase ItemContainer que se podrá utilizar para guardar o ocultar items.
La parte del veneno la definiremos como en la busqueda del tesoro que aún no esta implementado. Será necesario agregar esas clases.
En principio creemos que el mono será (o se podría componer con) un Character.

Para la segunda habitación podremos reutilizar parte del juego del Wolf y Torres de Hanoi, aunque hay que agregar a las torres la capacidad de configurar el tamaño de sus discos y que el personaje sea capaz de tomar un disco de la torre y agregarlo a su inventario.

Para pasar de una habitacion a otra utilizando una puerta reutilizaremos lo implementado en OpenDoor2 y CursedObject. Las clase Door puede configurarse con una función que contenga la condición de apertura.