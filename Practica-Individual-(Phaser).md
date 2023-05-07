# **Introducción**
En esta práctica hemos usado un motor de videojuegos para página web, el cual facilita muchas funcionalidades que haciéndolas en JS serían más complicadas, por ejemplo el tamaño de pantalla, botones interactuables de forma más dinámica, etc.
Hemos pasado el `Memory `que habíamos hecho en `JavaScript `en las anteriores practicas a `Phaser`, también ampliando lo que ya se había hecho añadiendo un nuevo modo de juego, mas opciones en el menú "`Options`", modificando la dificultad, etc.
***

# Descripción del diseño del juego
Se ha usado `VUE `para las paginas web necesarias que usen el mismo como el "`Options`" para hacer uso del `localStorage `de las opciones que tu guardas para luego cargarlo en una partida (funciona en los dos modos de juego) y también el menú "`Load`" y el "`Load Infinite Mode`", uno carga la partida del modo de juego normal y el otro del modo infinito (a pesar de que el nivel máximo es 100).

***

# Descripción de las partes mas relevantes de la implementación
Ha sido un reto el guardar las partidas y luego cargarlas porque en los dos modos de juego, tienen su respectivo modo de guardado, es decir en cada uno guarda una partida en un lugar diferente del `localStorage` uno en: `localStorage.partides` y el otro en `localStorage.partidesInfinitas`.
Tambien ha sido importante el modo de juego 2 el cual se va aumentando la dificultad haciendo que cuando el Nivel es par hará lo siguiente:
`if(i%2==0){`
         `this.tiempoEspera-=30;`
	 `this.restaPunts+=3;`
         `if(this.tiempoEspera<1) this.tiempoEspera=1;`
`}`
y si es impar simplemente aumentamos el numero de cartas:
` this.num_cards++;`
 `if(this.num_cards>=20) this.num_cards=20;`

Para finalizar, lo mas importante de todo ha sido el uso del "`SessionStorage`" para cargar la siguiente partida/nivel una vez has completado el actual pues ha habido problemas de guardado y el como se guardaban los datos.
***

# Conclusiones y problemas encontrados
La mayoría de problemas ha sido por el uso del "`this.`" y al querer hacer que se muestren las cartas unos segundos al entrar en partida no funcionaba pues había un bucle que nunca entraba y debía meter todo el código del "`onpointerup`" dentro del "`setTimeOut`" pero he tenido 2 problemas importantes:

1-El guardar partida, en el modo normal a la hora de guardar la partida y cargarla para luego saber que cartas estaban en "`Back`" no me lo hacia y se mostraban todas en `back`, el problema era el siguiente:
`this.arrayCartes=[];` aquí codifico que cartas estarán en `back `y cuales no, pues al cargar partida, en una parte del codigo, este array se inicializaba en un `for `todo a 0.

2-En el modo infinito, no se cargaba el nivel de partida cuando en el menú "`Options`" por ejemplo elegía empezar en el 44.

Para solucionarlo resulta que tuve que ir al "`methods`" en el "`save: function`" y resulta que me olvidé esta linea: 

`options_data.nivell=this.part;`

En conclusión, ha sido una buena practica para ampliar conocimiento de JS y el uso de un nuevo motor de juegos enfocado a pagina web el cual desconocía.

