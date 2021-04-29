Durante este proyecto se desarrollará una aplicación que se asemeje a un lenguaje de programación. Este pseudo lenguaje tendrá el nombre de C! y su sintaxis derivará del lenguaje C, esta aplicación tendrá una interfaz en la que se podrá visualizar los valores solicitados por el código, un log para el código desarrollado en la aplicación y el estado actual de la memoria RAM.

En este pseudo lenguaje se contará con cierto tipo de datos, como es el caso de int, float, long, char, con cada tipo teniendo un cierto numero de bytes que se les asignara información. Estos datos se manejarán como copias, menos el caso de las struct.

Las variables para C! se crearán en un servidor conectado por sockets a la interfaz. Este servidor recibirá instrucciones en formato json de parte de la interfaz y mediante estas asignara la cantidad de bytes correspondiente a cada una de las peticiones de la interfaz.

Ambos, el servidor y la interfaz serán programados en C++
