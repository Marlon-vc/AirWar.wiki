**Documentación**

1. **Breve descripción del problema**

   ​	Se debera desarrollar un juego de guerra aérea mediante estructuras de datos lineales y jerárquicas. Este juego consiste en la destruccion de los aviones que tienen una ruta la cual puede ir de aeropuertos a portaviones y viceversa, los aviones van por la ruta mas optima; para realizar esto se utiliza metodos de optimizacion por estructuras jerarquicas y lineales.

   ​	El jugador puede elegir la cantidad de aeropuertos y portaaviones que deseea generar. Y con el transcurso del tiempo en cada uno de estos aeropuertos se generaran aviones con su ruta optima y generada aleatoriamente. Asimismo cada ruta tendra un peso (esto se utiliza debido a los grafos) la peligrosidad de la ruta aumenta conforme se eliminen mas aviones por esa ruta. 

   ​	El usuario eliminara los aviones con la bateria anti aérea (arma), esta misma se mueve a una velocidad aleatoria y cambiante con el tiempo del juego. Al presionar una tecla del control (la cual puede ser editada por el jugador) se disparará un misil y se hay una colision con un avión esté se destruye. Los datos se deben mostrar, como la trayectoria, tiempo jugado, atributos de aviones, pesos de las rutas, entre otros.

2. **Planificación y administración del proyecto**

3. 1. **Lista de features**
   2. 1. Inicialización del juego.	
      2. Generación de rutas aleatorias.
      3. Calcular la ruta óptima de un aeropuerto a otro.
      4. Manejar niveles de peligro por ruta.
      5. Manejo de batería anti-aérea.

4. 1. **Historias de usuario**
   2. 1. Como usuario espero que la interfaz de inicialización sea sencilla de utilizar, para poder controlar bien el juego.
      2. Como usuario espero que se muestre un mapa del mundo para poder navegar por todo ese territorio.
      3. Como usuario espero que se generen aviones y aeropuertos de manera aleatoria en distintas posiciones del mapa para poder jugar correctamente.
      4. Como usuario espero que los aviones se comporten de forma diferente entre sí, siguiendo diferentes rutas a distintos tiempos, para tener una mejor experiencia de juego.
      5. Como usuario espero que los aviones tengan un sentido de “peligro”, es decir, que traten de evitar rutas peligrosas, tomando rutas alternas, para hacer el juego mas entretenido.
      6. Como usuario espero que haya una batería antiaérea para poder dispararle a los aviones. 
      7. Como usuario espero que los controles del juego sean fáciles de usar, para así tener una experiencia de juego más placentera.
      8. 1. Como usuario espero poder ver la información relevante del juego actual, para poder llevar registro de lo que sucede en el juego.

5. 1. **Historias de usuario por criticalidad**

**![img](https://lh4.googleusercontent.com/MbmxjwLmWIpqdGB4lxFvbqT19GuZtLvsxHZM6gx8olWiYbEk2HHnZwu8f2kCvEN_JGIr_9urpW03kOP0IoOf6dZtS0UIdGJs4D5yatFpBnj6Ab0EtJKljQO6rlVBSi3_hvYaTSI2)**

1. 1. **Plan de iteraciones que agrupen cada bloque de historias de usuario de forma que se vea un desarrollo incremental**
   2. 1. **Iteración 1**
      2. 1. Como usuario espero que la interfaz de inicialización sea sencilla de utilizar, para poder controlar bien el juego.
         2. Como usuario espero que se muestre un mapa del mundo para poder navegar por todo ese territorio.
      3. **Iteración 2**
      4. 1. Como usuario espero que se generen aviones y aeropuertos de manera aleatoria en distintas posiciones del mapa para poder jugar correctamente.
      5. **Iteración 3**
      6. 1. Como usuario espero que los aviones se comporten de forma diferente entre sí, siguiendo diferentes rutas a distintos tiempos, para tener una mejor experiencia de juego.
         2. Como usuario espero que los aviones tengan un sentido de “peligro”, es decir, que traten de evitar rutas peligrosas, tomando rutas alternas, para hacer el juego mas entretenido.
      7. **Iteración 4**
      8. 1. Como usuario espero que haya una batería antiaérea para poder dispararle a los aviones. 
      9. **Iteración 5**
      10. 1. Como usuario espero que los controles del juego sean fáciles de usar, para así tener una experiencia de juego más placentera.
          2. Como usuario espero poder ver la información relevante del juego actual, para poder llevar registro de lo que sucede en el juego.

2. 1. **Descomposición de historia de usuario en tareas**

   2. 1. **Historia de usuario i)**
      2. 1. Creación de ventana de inicio.
         2. Pedir al usuario la cantidad de aeropuertos a generar.
         3. Permitir al usuario iniciar el juego mediante un botón.	
      3. **Historia de usuario ii)**
      4. 1. Crear la ventana de juego.
         2. Cargar el mapa del mundo para la navegación de los aviones.
      5. **Historia de usuario iii)**
      6. 1. Generación de aviones aleatorios, así como aeropuertos.
         2. Mostrar los aviones y aeropuertos en el mapa.
         3. Mostrar los atributos de los aviones.
         4. Mostrar la ruta tomada por el avión en la pantalla.
         5. Generación de rutas entre aeroṕuertos y portaaviones de manera aleatoria.
         6. Cálculo de los pesos de las rutas.
         7. Mostrar el peso de las rutas en la interfaz.
         8. Mover los aviones por el mapa de un punto a otro.
      7. **Historia de usuario iv)**
      8. 1. Generar aviones en tiempos aleatorios.
         2. Escoger la ruta del avión aleatoriamente. 
      9. **Historia de usuario v)**
      10. 1. Aumentar el peligro al destruir un avión.
          2. Aumentar el peso de una ruta si se aumenta el peligro.
      11. **Historia de usuario vi)**
      12. 1. Mostrar la batería antiaérea en la pantalla de juego.
          2. Mover la batería de un lado a otro con velocidades aleatorias.
          3. Generar proyectiles cada vez que el jugador presiona el botón de disparar.
          4. Mover los proyectiles a diferente velocidad, dependiendo el tiempo que se presiona el botón de disparar.
          5. Manejar colisiones de los proyectiles con los aviones.
      13. **Historia de usuario vii)**
      14. 1. Manejar las entradas recibidas del usuario.
          2. Permitir configurar los controles del juego. 
      15. **Historia de usuario viii)**
      16. 1. Mostrar estadísticas del juego actual.

   3. 1. 1. **Asignación de tareas a cada miembro del equipo**

   4. | Brayan                                                 | Hazel                                                        |
      | ------------------------------------------------------ | ------------------------------------------------------------ |
      | Permitir al usuario iniciar el juego mediante un botón | Manejar las entradas recibidas del usuario                   |
      | Mostrar la batería antiaérea en la pantalla de juego   | Generación de rutas entre aeropuertos y portaaviones de manera aleatoria |
      | Aumentar el peso de una ruta si se aumenta el peligro  | Cargar el mapa del mundo para la navegación de los aviones   |
      | Escoger la ruta del avión aleatoriamente               | Permitir configurar los controles del juego                  |
      | Mostrar estadísticas del juego actual                  | Manejar las colisiones de los proyectiles con los aviones    |
      | Generar aviones en tiempos aleatorios                  |                                                              |

   5. | Paola                                                        | Marlon                                                       |
      | ------------------------------------------------------------ | ------------------------------------------------------------ |
      | Mostrar el peso de las rutas en la interfaz                  | Generación de aviones aleatorios, así como aeropuertos       |
      | Creación de ventana de inicio                                | Mover la batería de un lado a otro con velocidades aleatorias |
      | Generar proyectiles cada vez que el jugador presiona el botón de disparar | Aumentar el peligro de la ruta al destruir un avión          |
      | Mostrar los atributos de los aviones                         | Mover los aviones por el mapa de un punto a otro             |
      | Mostrar los aviones y aeropuertos en el mapa                 | Mover los proyectiles a diferente velocidad, dependiendo del tiempo que se presiona el botón de disparar. |
      | Crear la ventana de juego                                    | Cálculo de los pesos de las rutas                            |
      | Mostrar la ruta tomada por el avión en la pantalla           | Pedir al usuario la cantidad de aeropuertos a generar        |

 **Diagrama de clases**


  *Diagrama de clases del paquete Structures* 

![](https://github.com/Marlon-vc/AirWar/blob/master/res/Diagramas%20de%20clase/Captura%20de%20pantalla%20de%202019-06-17%2009-50-34.png)



*Diagrama de clases del paquete Sprites*

***

![](https://github.com/Marlon-vc/AirWar/blob/master/res/Diagramas%20de%20clase/Airport.png)

![](https://github.com/Marlon-vc/AirWar/blob/master/res/Diagramas%20de%20clase/Battery.png)

![](https://github.com/Marlon-vc/AirWar/blob/master/res/Diagramas%20de%20clase/Missile.png)

[](https://github.com/Marlon-vc/AirWar/blob/master/res/Diagramas%20de%20clase/Plane.png)

![](https://github.com/Marlon-vc/AirWar/blob/master/res/Diagramas%20de%20clase/Sprite.png)

![](https://github.com/Marlon-vc/AirWar/blob/master/res/Diagramas%20de%20clase/Package%20Sprites.png)


*Diagrama de clases del paquete Logic*


***

![](https://github.com/Marlon-vc/AirWar/blob/master/res/Diagramas%20de%20clase/Controller.png)

![](https://github.com/Marlon-vc/AirWar/blob/master/res/Diagramas%20de%20clase/InputHandler.png)

![](https://github.com/Marlon-vc/AirWar/blob/master/res/Diagramas%20de%20clase/Collision.png)

![](https://github.com/Marlon-vc/AirWar/blob/master/res/Diagramas%20de%20clase/Package%20Logic.png)

*Diagrama de clases del paquete GUI*

***

![](https://github.com/Marlon-vc/AirWar/blob/master/res/Diagramas%20de%20clase/GameWindow.png)

![](https://github.com/Marlon-vc/AirWar/blob/master/res/Diagramas%20de%20clase/InputConfigurator.png)

![](https://github.com/Marlon-vc/AirWar/blob/master/res/Diagramas%20de%20clase/Package%20Gui.png)

- **Descripción de las estructuras de datos desarrolladas**

  Se utilizo como estructura de datos listas enlazadas simple, las cuales consisten en el almacenamiento de nodos. Esta se utilizo en el almacenamiento de aeropuertos creados, también para los misiles.

  Para el manejo de grafos se utilizo una matriz de adyacencia la cual nos permite representar los nodos del grafo. Las matrices de adyacencia son únicas para cada grafo. 

- **Descripción detallada de los algoritmos desarrollados**

  Para calcular la ruta optima se utilizo el algoritmo de Floyd-Warshall el cual con la matriz de adyacencia nos permite analizar el grafo para encontrar el camino mínimo. 

  

- **Problemas encontrados en forma de bugs de github:** **En esta sección se detalla cualquier problema que no se ha podido solucionar en el trabajo.**

Hay mucha información sobre las estructuras necesarias (grafos) pero se requiere mucho tiempo para poder aplicarlas.

Dependencia de las tareas entre compañeros. 


  
***
