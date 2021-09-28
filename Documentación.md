
**Introducción**

De acuerdo al proceso práctico realizado, se basa en poner a prueba el buen manejo de programación, al programar un juego de tablero con conexión peer to peer. Para la creación de este, se investigó sobre los threads, sockets y conexión peer to peer, además se implementaron varios algoritmos vistos en clase. Se utilizó el lenguaje de JAVA y la plataforma de software JAVAFX para la elaboración del juego y el control de la interfaz.

Es importante mencionar el uso de patrones de diseños, diagramas de clases y la programación orientada a objetos para tener un mejor control del proyecto y disminuir los errores en el proceso de elaboración. Los patrones de diseños se implementaron a la hora de trabajar con la conexión peer to peer, para ayudarnos con una base general y tomar detalles del patron para resolver nuestros problemas. En los diagramas de clases se realizó un diagrama para desarrollar la estructura del proyecto y tener un mejor manejo de las clases y sus atributos.

El juego Math-Socket consiste en un tablero 4x4 en donde cada casilla tiene una funciona, las cuales pueden ser casilla de reto, casilla trampa o casilla túnel. El jugador debe moverse por el tablero hasta lograr llegar al final ayudándose de las casillas o bien perjudicarse a retroceder. El juego tiene una conexión peer to peer que permite conectarse Servidor-Cliente y tener la función de que los 2 puedan enviar y recibir información, esto facilita a la comunicación del juego, ya que es simétrico y tiene registros en tiempo real.

**Desarrollo de problemas**

Al principio se llegaron a tener problemas al instalar JAVAFX, ya que se tienen que instalar las librerías e importarlas para poder utilizarlas, ademas se tiene que agregar un vm de la ubicación de la carpeta para poder crear una interfaz gráfica. Luego de eso, se empezó a trabajar en la interfaz y agregando id a los objetos para poder identificarlos y utilizarlos. Finalmente se termina la ventana principal en donde el jugador debe ingresar su nombre y esperar al segundo jugador.

Se comienza a trabajar en la segunda ventana, la cual va a ser la ventana del juego. El primer paso fue crear las casillas como una lista doblemente enlazada. Se investigó bien sobre las listas y se puso en practica para ver cómo funcionaban. Seguido, se agregaron botones para el control de los dados y se comenzó a trabajar en el uso de Math.random() para el funcionamiento del dado, el ordenamiento de la lista para las casillas y los números enteros para el reto matemático. Se decide empezar a crear el servidor-cliente pero hubieron problemas y no lográbamos crear una conexión peer to peer, tuvimos que instalar unas librerías para que funcionara sin errores.

El icono del jugador va a ser una bola azul o una bola roja, el cual va a ir mostrando la posición de cada jugador en el tablero. Para lograr el movimiento se crearon un objeto en cada casilla que va va a ser visible o invisible dependiendo de la posición del jugador. Hubieron varios problemas al lograr mostrar la posición del jugador porque al caer en casillas trampa o casillas túnel, mostraba la posición al caer en la casilla y la posición actual, entonces se tuvieron que crear varias validaciones para solucionar ese problema.

D





**Diagrama de clases**
![](https://github.com/Allan19Prieto/Math-Socket/blob/master/MathSocket.pdf)

**Seccion de códigos importantes**

**Conclusiones**

**Referencias**