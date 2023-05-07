# **Introducción**
En esta práctica hemos usado un motor de videojuegos para página web, el cual facilita muchas funcionalidades que haciéndolas en JS serían más complicadas, por ejemplo el tamaño de pantalla, botones interactuables de forma más dinámica, etc.
Hemos pasado el Memory que habíamos hecho en JavaScript en las anteriores practicas a Phaser, también ampliando lo que ya se había hecho añadiendo un nuevo modo de juego, mas opciones en el menú "Options", modificando la dificultad, etc.
***

# Descripción del diseño del juego


***

# Descripción de las partes mas relevantes de la implementación
Ha sido un reto el guardar las partidas y luego cargarlas porque en los dos modos de juego, tienen su respectivo modo de guardado, es decir en cada uno guarda una partida en un lugar diferente del `localStorage` uno en: `localStorage.partides` y el otro en `localStorage.partidesInfinitas`.
Tambien ha sido importante el modo de juego 2 el cual se va aumentando la dificultad haciendo que cuando el Nivel es par hará lo siguiente:

***

# Conclusiones y problemas encontrados