
# SQL injection attack, querying the database type and version on MySQL and Microsoft

| Información | Detalles |
|---|---|
| Plataforma | PortSwigger |
| Categoría | SQL injection |
| Dificultad | PRACTITIONER |
| Estado | Solved |
| Herramientas | Burpsuite |
| Laboratorio | [Enlace al laboratorio](https://portswigger.net/web-security/sql-injection/examining-the-database/lab-querying-database-version-mysql-microsoft) |

## 1. Contexto

Sitio web de productos, vulnerable através de el filtrado de los productos.

## 2. Objetivo

Utilizar una SQL Injection, utilizando el ```UNION``` para conseguir el tipo y versión del MySQL y Microsoft donde corre.

El objetivo final es mostrar el string que contiene la versión de la base de datos.

## 3. Enfoque inicial

Sabemos donde se encuentra la vulnerabilidad, por lo cual el primer paso es interceptar la request que filtra productos por una categoría y mandarla al repeater para poder cambiar qué enviamos por ahí hasta obtener el string solicitado.

## 4. Proceso de resolución

![alt text](assets/03/image.png)

Lo primero es preguntarme cómo se puede saber la versión de la base de datos que está corriendo, para esto, en vez de googlearlo portswigger cuenta con una Cheat Sheet con un montón de payloads útiles para los ejercicios, dentro de esto está el siguiente: 

![alt text](assets/03/image-1.png)

Con esto ya podemos armar lo que necesitamos enviar, pareciera que dentro del filtro, donde en este caso se envía 'Gifts' , tenemos que agregar un ```SELECT @@version``` a través del operador ```UNION``` para concatenar ambas operaciones y se desplieguen como un mismo resultado.

![alt text](assets/03/image-2.png)

La primera prueba enviando de manera básica devuelve un Internal Server Error, donde ahora la búsqueda es cuál es la forma correcta de escribirlo para que el servidor responda a la solicitud.

Dentro de la hoja de trucos se puede leer que es normal que los motores rechacen palabras del lenguaje que lleguen como entrada, pero para evitar esto se puede enviar lo que se conoce como "comentarios versionados" los cuales pueden ocultar las palabras del lenguaje del motor de la base de datos, dado que esta lo que hace es correr el contenido de dichos comentarios, por lo cual si envio (en este caso particular de MySQL) /*!SELECT*/ la base de datos correrá "SELECT", sabiendo esto paso a reformular lo que envio en el filtro.

![alt text](assets/03/image-3.png)

De todas formas no es correcto dado que el error persiste, dentro de la investigación de por qué falla encontré que hay que ver cuantas columnas devuelve la query que estoy intentando construir,al utilizar el filtro tenemos una, la que responde a esa búsqueda, pero falta una segunda la cual muestra el resultado del select, para esto lo que podemos hacer es agregar esa columna extra en forma de null de la siguiente forma:

![alt text](assets/03/image-4.png)

Al comprobar que el Internal Server Error era por esto y no por utilizar palabras del lenguaje, decidí probar sin los comentarios extras que había integrado, volviendo al primer enfoque, y para eliminar todo el texto que trajo referente a los products "Gifts" decidí sacar dicho filtro en busca de solo el texto solicitado y al final de la linea, como esta vez sabemos que estamos en un MySQL utilizamos el comentario (#) de este motor para que todo lo que siga luego del filtro quede sin correr.

![alt text](assets/03/image-6.png)


## 5. Resultado

![alt text](assets/03/image-5.png)

Como podemos observar, efectivamente logramos obtener la versión que se solicitaba.

## 6. Aprendizajes

- Nuevas sintaxis útiles para explorar distintas cosas y necesidades de la base de datos.
- Cambio en el modo de hacer el típico comentario final que invalida todo lo que viene luego de la consulta, en este caso particular es necesario para que la comilla que quedó sola no genere el error.
- Internal Server Error al no tener en cuenta la cantidad de columnas de salida que genera la query que estoy construyendo, es importante investigarlo o probarlo en un pequeño entorno de pruebas para ver visualmente esto y poder razonar. En este caso en particualr la web espera una response de 2 columnas de datos, pero el ```@@version``` solo trae una es por esto que para satisfacer la necesidad de la web y no genere un error adicionamos una extra de valor null para que se pueda desplegar.

## 7. Referencias

- [Cheat Sheet](https://portswigger.net/web-security/sql-injection/cheat-sheet)
