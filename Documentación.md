**Documentacion Proyecto Algoritmo y Estructura de Datos I**

**Li Hao Allan Chen Liang-2019049482** /
**Allan Ruben Prieto Badilla-2021032988**

***

**Introducción**

Como parte del desarrollo del juego, se tomó de ejemplo el juego clásico "Serpientes y Escaleras" para entender el funcionamiento de las casillas trampa como si fuera una serpiente, o ya sea el túnel como si fuera una escalera. El presente documento tiene como objetivo explicar el proceso del proyecto, el manejo de Diagramas de clases para modelar la solución del trabajo, los resultados, conclusiones y las referencias consultadas.

De acuerdo al proceso práctico realizado, se basa en poner a prueba el buen manejo de programación, al programar un juego de tablero con conexión peer to peer. Para la creación de este, se investigó sobre los threads, sockets y conexión peer to peer, además se implementaron varios algoritmos vistos en clase. Se utilizó el lenguaje de JAVA y la plataforma de software JAVAFX para la elaboración del juego y el control de la interfaz.  

Es importante mencionar el uso de patrones de diseños, diagramas de clases y la programación orientada a objetos para tener un mejor control del proyecto y disminuir los errores en el proceso de elaboración. Los patrones de diseños se implementaron a la hora de trabajar con la conexión peer to peer, para ayudarnos con una base general y tomar detalles del patron para resolver nuestros problemas. En los diagramas de clases se realizó un diagrama para desarrollar la estructura del proyecto y tener un mejor manejo de las clases y sus atributos. La Programación Orientada a objetos, o mejor conocida como POO por sus siglas en inglés, nos permite a tener un código más ordenado y eficiente a la hora de reutilizar código, ya sea heredando atributos de la clase Padre.

El juego Math-Socket consiste en un tablero 4x4 en donde cada casilla tiene una funciona, las cuales pueden ser casilla de reto, casilla trampa o casilla túnel. El jugador debe moverse por el tablero hasta lograr llegar al final ayudándose de las casillas o bien perjudicarse a retroceder. El juego tiene una conexión peer to peer que permite conectarse Servidor-Cliente y tener la función de que los 2 puedan enviar y recibir información, esto facilita a la comunicación del juego, ya que es simétrico y tiene registros en tiempo real.

***

**Desarrollo de problemas**

Al comenzar el proyecto se decidió crear el repositorio en GitHub para tener un mejor control de código y poder trabajar en conjunto sin ningún problema. Se crearon varios branches para trabajar cada uno en una parte del proyecto y evitar los conflictos. Se hizo un intento de prueba para manejar bien los controladores y saber en qué momento utilizar el commit, pull, push, fetch y rebase. 

Al principio se llegaron a tener problemas al instalar JAVAFX, ya que se tienen que instalar las librerías e importarlas para poder utilizarlas, ademas se tiene que agregar un vm de la ubicación de la carpeta para poder crear una interfaz gráfica. Luego de eso, se empezó a trabajar en la interfaz y agregando id a los objetos para poder identificarlos y utilizarlos. Finalmente se termina la ventana principal en donde el jugador debe ingresar su nombre y esperar al segundo jugador.

Luego de tener claro el funcionamiento del juego, se decide empezar con el diagrama de clases, creando las clase principal que en este caso seria él tablero, ya que contiene todo el funcionamiento del juego y hereda a las otras clases. Consiguiente se agregan sus atributos y métodos para tener una visualización de cómo pueden ser el resto de clases y que van a heredar del Padre. Por ultimo se definen las subclases con sus métodos y atributos.

Ya comenzado el diagrama de clases, se empieza a trabajar en la segunda ventana, la cual va a ser la ventana del juego. El primer paso fue crear las casillas como una lista doblemente enlazada. Se investigó bien sobre las listas y se puso en practica varias veces para ver cómo funcionaban y tener una idea . Seguido, se trabaja con un while para darles el valor de casilla, reto o túnel a cada nodo de la lista utilizando Math-random() para acomodarlos aleatoriamente y sin que se repita el numero. También, se uso el Math.random() para el funcionamiento del dado y los números enteros para el reto matemático.

A cada uno de las casillas de reto se le asigna un operador matemático(+,-,*,//) añadiendo los valores aleatorios del 1 al 50 para la operación. Para las casillas de Trampa, se valida que sea una casilla de Trampa y retrocede al jugador 3 casillas, al igual se utiliza el mismo algoritmo para las casillas de túnel, solo que en este caso, el numero de casillas que avanza dependen de un numero aleatorio, el cual se define del 1 al 3.

Se decide empezar a crear el servidor-cliente pero hubieron problemas y no lográbamos crear una conexión peer to peer. Primero 
creamos una conexión Servidor-Cliente para implementar los sockets y poder analizar el funcionamiento para adaptarlo a una conexión peer to peer. Posteriormente, se instala un documento .jar para poder iniciar la conexión Peer to peer y que el servidor y cliente puedan enviar/recibir información.

El icono del jugador va a ser una bola azul o una bola roja, el cual va a ir mostrando la posición de cada jugador en el tablero. Se logró añadir bolas en todas las casillas del tablero pero el movimiento del jugador todavía no f Para lograr el movimiento se crearon un objeto en cada casilla que va va a ser visible o invisible dependiendo de la posición del jugador. Hubieron varios problemas al lograr mostrar la posición del jugador porque al caer en casillas trampa o casillas túnel, mostraba la posición al caer en la casilla y la posición actual, entonces se tuvieron que crear varias validaciones para solucionar ese problema.

En consecuencia, se decide ir incorporando la estructura del juego al servidor y cliente para que funcione el multijugador a través de una red. Hubieron varios errores al correr el programa porque los sockets se caían al recibir información del cliente (el nombre), esto debido a que no integramos los Threads para que controlaran la conexión. Así que se incorporó un Thread para controlar el socket de conexión y varios Threads para el funcionamiento del juego.

Ya terminado la parte del servidor-cliente, se comienza a trabajar en el mensaje del ganador. Se necesita tener una validación para identificar que un jugador llegó a la casilla fin y mostrar el mensaje "Ganador" en la pantalla del ganador y viceversa. Al mostrar el mensaje "Ganador" se agrega un botón para terminar el juego y apagar la conexión servidor-cliente.

***

**Diagrama de clases**

![](https://github.com/Allan19Prieto/Math-Socket/blob/master/Wiki%20images/MathSocket-2.png)

***

**Resultados**

![](https://github.com/Allan19Prieto/Math-Socket/blob/master/Wiki%20images/Pantalla%20Servidor-Cliente.png)
**Pantalla Servidor-Cliente**

Se logra crear una pantalla para el Servidor y otra para el cliente, en donde los jugadores pueden ingresar sus nombres y esperar a que estén conectados para iniciar el juego. Esta ventana es la principal y contiene labels, textfield, botones y un rectángulo para el icono del juego. Se utiliza la aplicación SceneBuilder para agregar todos los controladores, asignarles una función y añadirles su respectivo id para poder manipularlos.

![](https://github.com/Allan19Prieto/Math-Socket/blob/master/Wiki%20images/Pantalla%20de%20Juego.png)
**Pantalla de Juego**

Muestra la pantalla de juego, donde se incluyen el tablero, botones para mostrar el tablero y para tirar el dado, nombre de los jugadores, labels para mostrar el numero de casillas que se puede mover y la posición de cada jugador.

![](https://github.com/Allan19Prieto/Math-Socket/blob/master/Wiki%20images/Mostrar%20Tablero.png)
**Mostrar Tablero**

Genera aleatoriamente las funciones de cada casilla y las asigna en la lista anidada para que el jugador pueda saber la información de las casillas.

![](https://github.com/Allan19Prieto/Math-Socket/blob/master/Wiki%20images/Movimiento%20del%20jugador.png)
**Movimiento del Jugador**

Ya mostrado el tablero, el jugador puede comenzar a lanzar el dado para definir la cantidad de casillas en las cuales se puede mover, si se mueve 3 casillas desaparece el punto en donde se encuentra y se dibuja en la posición actual(Posición anterior + Numero de dado).

***

**Conclusiones**

1. Tras el análisis de los diagramas de clases, podemos deducir qué es bastante util para tener una vision sobre la estructura del proyecto y manejar de forma correcta el uso de las jerarquías de clases. En proyectos pasados, al programar un juego se tenían problemas al crear las clases y sus atributos, ya que no teníamos un prototipo de la estructura del proyecto, esto provocaba que tuvieras mas errores y la solución es mas complicada

2. Para ilustrar mejor los resultados del juego en cuanto a conexión, la red peer to peer fue un éxito, para lograr una comunicación igualitaria para ambos. Agregándole a esto, el servidor-cliente es una conexión TCP, principalmente porque funciona mejor para juegos de turnos, ya que garantiza la entrega de paquetes de mensajes. Así ayudando a la entrega del numero del dado, el nombre del jugador, posición de cada jugador, entre otros. 

3. A modo de conclusión las listas doblemente enlazada, son una excelente herramienta, para almacenar datos, ya que permiten un fácil acceso a cada dato, no importa en la posición en la que nos encontremos, ya que tiene punteros que comunican tanto al nodo anterior como el nodo siguiente, y facilita guardar la información necesaria para realizar el juego así como el tablero que correspondía, el uso de estrictas de almacenamiento tienen posibilidades infinitas si se saben utilizar, ya que podemos guardar todo tipo de datos y adaptar estás estructuras a las necesidades de un problema planteado,  con esto se aprendió que el la manera de guardar y recorrer la información estás estructuras de datos, es más dinámica y sencilla, que a utilizar el guardado en memoria convencional.

4. Finalmente, utilizamos JAVAFX, por su facilidad en la hora de generar HTML, ya que es muy interactivo, al implementar el método de drag and drop, permite una manipulación bastante más fácil, en comparación con otras librerías como lo son Swing y jframe. Javafx es muy amigable, y su manera de funcionar el código HTML y el código lógico de en java solo requerimos de un controlador, el cual será como un intermediario entre lo gráfico y la lógica de este proyecto, y así en dónde se requiera utilizar, nos abre un mundo más amplio de posibilidades y ayuda al ahorro de tiempo, de desarrollo

***

**Referencias**

Abdul, N. (2007). Peer-to-Peer Programming. http://cs.berry.edu/~nhamid/p2p/ 

Tutor de Programación.(2017). JavaFX Tutorial de Introducción. http://acodigo.blogspot.com/2017/02/javafx-tutorial-de-introduccion.html

Meza,J.D. (2021). Usando sockets en Java: Una simple aplicación cliente servidor usando sockets. https://www.programarya.com/Cursos-Avanzados/Java/Sockets

Mahrsee, R. (2018). Introducing Threads in Socket Programming in Java. https://www.geeksforgeeks.org/introducing-threads-socket-programming-java/

Shvets, A. (2019). Sumérgete en los patrones de diseño. Jorge F. Ramírez Ariza.




