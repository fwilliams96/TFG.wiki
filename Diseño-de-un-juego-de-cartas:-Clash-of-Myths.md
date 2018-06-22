### Test análisis jugabilidad del videojuego Clash of Myths

Buenas a todos,
Mi nombre es Francisco Javier Williams Monardez, estoy cursando último año del grado de Ingeniería Informática en la Universidad de Barcelona y me encuentro realizando el Trabajo de Fin de Grado. Mi trabajo corresponde a la realización de un videojuego de cartas entretenido para móvil y tablet (solo Android), que permita incluir de forma adicional contenidos de aprendizaje sin quitarle diversión al juego. Con tal de extraer resultados sobre la jugabilidad de mi videojuego, necesito realizar un pequeño test a diferentes usuarios que permitan defender el resultado final de mi trabajo.

Para ello se deben seguir los siguientes puntos:

1) En primer lugar, podéis descargar el APK del siguiente link:
https://drive.google.com/file/d/1YL9124V-kxSiwTGdJHhF1qfm1ji0XMlA/view?usp=sharing

Si no os funciona, probad con el siguiente:
https://drive.google.com/file/d/1YGMavrt8YtTWmsakrYBl_BNvx9_AP9dG/view?usp=sharing

2) Una vez realizado esto, debéis instalarlo dando permisos en ajustes de seguridad, tal y como se puede ver en la siguiente imagen:

[[https://github.com/fwilliams96/TFG/blob/master/Docs/OrigenDesconocido.jpg|alt=permisos]]

3) Una vez se instale e inicie el videojuego, hay que registrarse introduciendo el correo electrónico y una contraseña (el juego requiere conexión a internet).
A continuación, enumero los conceptos necesarios para responder a las preguntas del test sin problemas. 
* Ver todas las cartas adquiridas:
Cuando se abre el videojuego, por defecto se abre la pantalla de inventario, donde se pueden ver todas las cartas que el videojuego te ha proporcionado, al registrarte el juego te da 8 cartas iniciales pero en total existen 20 cartas diferentes.
Si tocas una carta se abrirán las opciones de la carta. Estas opciones son para visualizar la carta, añadir item (aumentar su progreso) y evolucionarla.

[[https://github.com/fwilliams96/TFG/blob/master/Docs/opcionesCarta.png|alt=opcionesCarta]]

Nota: Dentro de la opción añadir item, el ítem se añade solo con tocarlo.

Además de las cartas, arriba a la derecha se puede ver la sección de ítems, donde se encuentran los elementos del juego que tenéis hasta el momento, y los cuales sirven para aumentar el progreso de una carta.
* Editar mazo de batalla:
El mazo de batalla, es el mazo con el que iréis a batallar, dispone de 8 cartas, y se puede cambiar en el menú de batalla. La primera vez que se inicia el juego no tiene mucho sentido cambiar el mazo puesto que solo se dispondrá de 8 cartas.

[[https://github.com/fwilliams96/TFG/blob/master/Docs/editarMazo.png|alt=editarMazo]]

* Cambiar configuración de la partida: 
Dentro del menú perfil (el de más la derecha), hay un menú de ajustes que también muestra el nivel y experiencia del jugador. La configuración de partida es la sección de la derecha llamada > parametrización. Esta se aplica tanto para la recolección de ítems como en la batalla y especifica el formato en que se mostrarán los números. En el caso de ítems servirá para indicar si se mostrarán en forma de unidades, fracciones o porcentajes (sección items del menú inventario).
En el caso de batalla, servirá para indicar como se mostrará el daño de los jugadores y la vida del jugador contrincante.
Si se usan los tipos configuración porcentaje o fracciones, aportan más experiencia al jugador (subir de nivel) que si se usan enteros.

[[https://github.com/fwilliams96/TFG/blob/master/Docs/menuPerfil.png|alt=ajustesPerfil]]

* Iniciar partida:
Para iniciar partida se debe ir al menú de batalla, en la opción de "jugar". Una vez hecho esto se mostrarán los dos jugadores en medio y cada uno irá para su esquina del tablero. Luego se repartirán las primeras 4 cartas disponibles para cada uno y finalmente se empieza el turno un jugador aleatoriamente (vosotros o la máquina).
Dentro de la partida, existen dos tipos de cartas: las criaturas y las mágicas. Ambos son llamados en el juego como entes, la criatura o mágica aparece una vez se ha lanzado una carta al terreno de batalla.
Cuando el turno es vuestro, podéis realizar dos acciones: tirar cartas a vuestro terreno de batalla, en caso de que se dispongáis del maná suficiente (se marca con el borde de color verde) o realizar una acción con algún ente que tengáis. 
Para usar el ente, debe estar marcado con el borde de color verde (al igual que las cartas), ya que apenas se lanza un ente al terreno de batalla no se puede realizar ninguna acción con él. Una vez está listo, dependiendo del tipo de ente se pueden realizar dos cosas:
1) Activar un efecto, en caso de que se trate de una mágica (existen 4 diferentes). Las mágicas solo son de un uso, una vez activada desaparece del terreno de batalla.
2) Cuando se lanza una criatura al terreno de batalla, se deberá elegir si se quiere posicionar en ataque o defensa. Si se encuentra en posición de ataque y se encuentra preparada, se puede atacar al enemigo (si el enemigo no tiene entes en la mesa puedes atacarlo directamente!!). En cambio si se encuentra en defensa, no se puede atacar. La diferencia radica en que una carta de defensa bloquea el daño recibido (absorbiendo tanto daño como defensa tenga), y en caso de morir, el daño recibido a vuestro jugador será la resta del ataque del enemigo menos la defensa de vuestra criatura. 
Cabe añadir que si se ataca con una criatura, no se puede volver a posición de defensa en el mismo turno.

[[https://github.com/fwilliams96/TFG/blob/master/Docs/batalla.png|alt=batalla]]

4) Después de haber entendido como funciona el juego, se os pedirá un mínimo de 3 acciones antes de contestar al cuestionario. 
La primera acción es realizar una partida sin tocar ningún ajuste del perfil, la segunda cambiando el tipo de configuración de batalla a porcentaje y la tercera (sin llegar a hacer una partida) se trata de modificar la configuración de item a fracción y posteriormente añadir un item a cualquier carta en el menú inventario.

Una vez hecho estas 3 acciones, debéis ir al siguiente cuestionario y responder a las preguntas que se encuentran dentro. Dentro se piden datos básicos como el email registrado en el videojuego, la edad y el sexo. Estos datos solo serán utilizados para extraer resultados del videojuego con diferentes usuarios, no se usarán para otros motivos ni se compartirán. 

El link del cuestionario es el siguiente:
https://docs.google.com/forms/d/e/1FAIpQLSf97dE6UlPquQPxGvztWNcOfTplOHU9L4mZD_nGDlUvotBTRw/viewform?usp=sf_link

Y ahora, ¡divertíos!

Gracias por vuestra atención.

Francisco Javier Williams Monardez.