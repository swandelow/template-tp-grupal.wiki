## Impacto en el motor de juegos

1-
Para modelar el paso del tiempo en el engine, deberíamos agregar un Timer y un TimeOutHandler, que este último conozca a los objetos a los cuales tiene que cambiarles el estado, una vez que su tiempo se haya excedido. Con respecto a los objetos del engine no hay que modificar nada, debido a que ya tienen un mapa para modelar los posibles estados y este puede ser modificado por el ya mencionado TimeOutHandler.

2-
Para el movimiento random entre habitaciones no habría mayor inconveniente, solamente hay que agregar que el objeto deseado cambie, de manera random, su currentStage por otro. Si esta funcionalidad se quiere realizar con respecto a un periodo de tiempo, se puede aplicar el concepto explicado en la respuesta anterior.