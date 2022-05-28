# Práctica 1: Tienda básica

## Índice
* [Documentación técnica](#Documentación-técnica)  
  * [Back End | servidor web](#Back-End)  
  * [Front End | navegador](#Front-End)  
* [Manual de usuario](#Manual-de-usuario) 
* [Enlaces](#Enlaces) 
* [Licencia](#Licencia)  

## Documentación técnica
El objetivo de esta práctica es crear una tienda on-line con las funcionalidades básicas, apoyado en la creación tanto de un servidor web (back-end) como en la presentación al usuario (front-end).

* ### Back End
Se crea un servidor web utilizando nodejs, situado en el archivo tienda.js, con las siguientes características:
  * **Puerto** de escucha: 9090
  * **Módulos** utilizados: url, http, fs.
  * Creación del servidor: **http.createServer(function(req, res){}**. Tiene función de retrollamada, donde req es la solicitud y res la respuesta.
  * Se analiza el recurso que el cliente solicita y según su extensión se realiza una acción un otra.
  * Además, usando **res.writeHead()**, se envía en la cabecera de los mensajes de las respuestas un mensaje de 200 OK si la página es encontrada, o de 404 NOT FOUND si no lo es, además de su correspondiente fichero html en cada caso.
- Se activa el servidor creado, escuchando en el puerto definido, con **server.listen(PUERTO)**.

* ### Front End
Esta no es ni más ni menos que una tienda de zapatillas, donde todo aquel apasionado de la moda se podrás sentir identificado.
Nos encontramos en la página principal con un menú donde hay una serie de enlaces a diferentes páginas html (Página principal, Contacto, Conócenos...)
Esta página principal nos muestra tres clases de productos (High Tops, Low Tops, Specials), las cuales incorporan cada una diferentes enlaces al producto especifico que se muestra. Se utilizan ficheros **html **para mostrar cada una de las páginas y enlaces y **css** para dotar estas páginas del mejor estilo posible. En el momento en el que no se encuentra una de las páginas buscadas nos aparece una página de error (error.html).

## Manual de usuario
 En este apartado se explica cómo se hace para arrancar, parar, configurar o modificar la tienda desde node:
 1. Tener nodejs instalado en el ordenador.
 2. Descargar la carpeta P1 de este repositorio.
 3. Abrir el terminal, introducir la dirección en la que se encuentra los ficheros de la práctica descargados, y a continuación escribir **node tienda.js**
4. Abrir un navegador e introducir la dirección IP de localhost (127.0.0.1) y el puerto donde escucha el servidor (9000), con este formato: **127.0.0.1:900**
5. En este punto ya estarás dentro de la tienda, ¡solo te queda explorar!.

## Enlaces
* [Mi repositorio](https://github.com/JoseBonoko/LTAW-Practicas)
* [Wiki principal de la asignatura](https://github.com/myTeachingURJC/2021-2022-LTAW/wiki)  
* Lenguaje de marcado [markdown](https://es.wikipedia.org/wiki/Markdown), para la creación de la wiki.  

## Licencia
<a rel="license" href="http://creativecommons.org/licenses/by-sa/3.0/es/"><img alt="Licencia Creative Commons" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/3.0/es/88x31.png" /></a><br />Esta obra está bajo una <a rel="license" href="http://creativecommons.org/licenses/by-sa/3.0/es/">Licencia Creative Commons Atribución-CompartirIgual 3.0 España</a>.