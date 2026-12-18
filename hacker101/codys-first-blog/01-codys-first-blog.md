# Cody's First Blog

| Información | Detalles |
|---|---|
| Plataforma | Hacker101 CTF |
| Categoría | Web |
| Dificultad | Moderate |
| Estado | En progreso |
| Herramientas | Burp Suite |
| Flags | |
| Desafío | [Enlace al desafío](https://ctf.hacker101.com/ctf) |

## 1. Contexto

La aplicación como su nombre indica es un blog personal de un usuario llamado Cody`.

## 2. Objetivo

Buscar y explotar vulnerabilidades para capturar las 3 flags disponibles en la web.

## 3. Enfoque inicial

Explorar la web, las funcionalidades que tenemos disponibles interceptandolo todo en Burpsuite para un análisis y posteriores ataques para explotar las vulnerabilidades.

## 4. Proceso de resolución

### 4.1 Reconocimiento inicial

![alt text](assets/image.png)

- Hallazgos en la web:
    - PHP nativo como tecnología, especificado por el creador de la web.
    - Tiene la funcionalidad de subir archivos.
    - Utiliza la funcionalidad `include()`.

Para investigar específicamente sobre esa función investigué en el [Manual de PHP](https://www.php.net/manual/es/function.include.php)

Como siguiente paso al ser web vemos el código que renderiza en busca de más información.

![alt text](assets/image-1.png)

Podemos observar que tiene un `TAG <a>`(el cual genera un hipervínculo) comentado, que nos muestra la ruta para loguear como `admin` 

La siguiente cosa que me llama la atención es el `form`, que tiene un atributo `method` con el `POST` para enviar los comentarios.

Ahora que no queda nada más utilizamos la funcionalidad del enviar un comentario, la cual nos redirecciona a una confirmación de que el comentario fue enviado pero nos menciona que queda pendiente a aprobación.

![alt text](assets/image-2.png)

Ahora veamos el POST que envío el submit del FORM en Burp.

![alt text](assets/image-4.png)

Ahora que ya hicimos la revisión entera, intentemos ir por el primer camino disponible que encontramos, intentar entrar a la ruta del panel del admin como primer paso, pensando también en que a través de este pueda existir una forma de aprobar el comentario que intentamos enviar.

![alt text](assets/image-5.png)

![alt text](assets/image-6.png)

### 4.2 Flag 0

#### Observación

Sabemos que Cody utilizó PHP nativo y tenemos un campo para agegar comentario que sabemos que al enviarlo nos lleva a una página de confirmación, la primera acción sería enviar código PHP malicioso para obtener información de la web.

Para esto fue necesario aprender lo básico de php para entender como funciona esto de forma nativa para desarrollo web y que opciones tengo [W3School PHP](https://www.w3schools.com/php/php_syntax.asp)

![alt text](assets/image-7.png)

Utilizando la consola interactiva de la web aprendí que la web ejecuta todo lo que se encuentra dentro de `<?php ?>` dado que el lenguaje entiende que es un script que debe ejecutar.

El intento será de enviar un script en el comentario para mostrar información útil, para esto hacemos una investigacion de cuales son los comandos para obtener información sobre PHP y específicamente sobre la web que estamos buscando vulnerar.

[PHP option/info](https://www.php.net/manual/en/ref.info.php)

Resultan especialmente útiles `phpversion();` dado que generalmente conviene obtener dicha información para buscar CVE asociadas.

#### Hipótesis

Enviar el comando `phpversion()` dentro de un script php para obtener información de la version, dado que la web podría interpretar el comentario como código PHP.

#### Proceso

![alt text](assets/image-9.png)

#### Vulnerabilidad identificada

`Code injection (PHP)` en este caso, consiste en ejectuar código que es ejecutado por la aplicación.

Es una inyección de código del lado del servidor.

#### Resultado

![alt text](assets/image-8.png)

### 4.3 Flag 1

#### Observación

Ahora seguimos con la siguiente pista que encontramos al inspeccionar la página, la URL para entrar al panel de administrador:

`?page=admin.auth.in`

![alt text](assets/image-10.png)

Primero vemos como funciona el enrutamiento, en vez de utiliza /api/admin/etc utiliza e parámetro page para navegar a distintos sitios de la web y pareciera que a través del `.auth` agrega dicha funcionalidad al intentar acceder.

#### Hipótesis

Elimianar el módulo extra para intentar sortear la autenticación.

#### Proceso

![alt text](assets/image-11.png)

Al dejar solo `admin` como vemos no funciona como esperabamos, por lo que haciendo un poco de investigación para saber si es útil el `.inc` que también eliminé

![alt text](assets/image-12.png)

Ahora la idea es probar `?page=admin.inc` para ver si eso elimina el warning.

#### Resultado

![alt text](assets/image-13.png)

Como podemos observar, ahora si logramos sortear la autenticación con sólamente borrar ese módulo de la ruta y obtenemos la flag.

La técnica utilizada es lo que se conoce como `	Authentication Bypass`

#### Vulnerabilidad identificada

`Broken Access Control`, ya que permite acceder a funcionalidades administrativas sin pasar por el proceso de autenticación.

Desde el punto de vista del desarrollo, el problema está en que la funcionalidad administrativa no valida por sí misma los permisos del usuario que intenta acceder a ella.

Esto permite realizar una `escalada vertical de privilegios`, obteniendo acceso a funcionalidades que deberían estar reservadas para un administrador.

### 4.4 Flag 2

#### Observación

Para esta última fag, no tenía nigun otro lugar que probar nada, ya que habeia usado la ruta comentada y el único input de la web, pero es acá, donde recordé que hay dos cosas que aún no he utilizado.

- Los comentarios que envia un usuario común deben ser aprobados por el admin, por lo cual pareciera que algúnas cosas no se ejecutarían como si fue el caso de `phpversion()` en la primera flag.
- Cuando intenté navergar a `?page=admin` me tiró un warning el cual resulta me da información de la estrucutra de la web por detras `/app/index.php`

A esto le sumamos que sabemos que es una web personal local, por lo cual pareciera que no tiene muchos más aarchivos y es dentro del index dónde está todo, por lo cual es este lo único que nos falta ver.

Para esto

#### Hipótesis

Leer qué tiene el index en búsca de la última flag.

#### Proceso

Como primer paso, sabiendo que es una web personal debe tenr accesibe el `localhost` que es donde corre la misma, la idea sería utilizar este para llegar al archivo saltando el script php que nos da error como podemos ver a continuación:

![alt text](assets/image-15.png) 

Como vemos falla dado que no se encuentra el servicio/archivo localhost.php que quiere incuir el include().

Al agregar index, vemos que si funciona dado que se encuentra el archivo `index.php`

![alt text](assets/image-16.png)

Una mini investigación para responder a la pregunta de por qué aparece doble la sección de comentarios es porque localhost apunta por defecto a index, pero como el include() buscaba el archivo en la ruta dada, index específicmente en este caso, si enviamos solo localhost falla ya que no existe, pero si la agregamos al final como hicimos en este caso encuentra e incluye el archivo, y lo que ocurre de fondo es que llamamos a index.php junto con index.php nuevamente por lo cual ocurre este mostrar doble la sección.

Pero sigamos, lo que buscamos no es que nos cargue/renderice el index sino leer todo lo que contiene en busca de una posible flag dentro, para esto al no saber qué podría usar fui a investigar directamente sobre [file](https://www.php.net/manual/es/function.file.php) y aunque no encontré nada útil si lo hice en las sugerencias del manual donde me dio la opción [readfile()](https://www.php.net/manual/es/function.readfile.php) el cual hace literalmente lo que queriamos, lee el archivo y lo envía al buffer de salida.

![alt text](assets/image-17.png)

Dato curioso, al enviar esto, como estamos ejecutando un script inesperado dentro osea utilizando nuevamente el `Code injection` nos vuelve a dar la primera flag.

![alt text](assets/image-18.png)

Acá es donde entra el cómo vemos el resultado de ese código, dado que al inspeccionar la página no se despliega nada dado que solo da una confirmación y espera redireccionarnos hacía atrás

![alt text](assets/image-19.png)

![alt text](assets/image-20.png)

Acá entra lo último de funcionalidad de la web que aún no habías utilizado, que es entrar al panel del admin para aprobar el comentario así se carga en el index.php , para así mostrarnos allí el resultado.

![alt text](assets/image-21.png)

Como vemos en burp tras darle el `Approve comment` nos devuelve el 200 ok

![alt text](assets/image-22.png)

![alt text](assets/image-23.png)

Al intentarlo dos veces por no entender qué estaba mal, al ver que se duplica el mensaje me hizo pensar que simplemente usé las comillas incorrectas, así que haré el proceso nuevamente pero con comillas dobles dentro del `readfile("index.php")`

![alt text](assets/image-24.png)

Nuevamente no era eso, pensando en cómo había ejecutado en la primera flag el `phpversion();` entendí que lo que falta realmente es el `;` para que corra.

![alt text](assets/image-25.png)

Ahora si al aprobar este último vemos que en el render ya aparecen los hr que generaban los anteriores.

![alt text](assets/image-26.png)

Pensando en por qué esto no funciona entendí que lo que pasa es que no estoy imprimiendo nunca lo que leo, dado que el readfile() devuelve la cantidad de bytes leídos (o false si falla) pero como no se mostraba de ninguna forma decido probar `echo` para intentar mostrarlo, dado que no se exactamente cómo funciona el render de comentarios aprobados.

![alt text](assets/image-27.png)

#### Resultado

![alt text](assets/image-28.png)

Ahora si, en el view-source encontramos la flag que estaba escondida dentro del index.php

#### Vulnerabilidad identificada

- `Information Disclosure` dado que el Warning revela información de la estructura interna del servidor.

- `Source Code Disclosure` exposición del código fuente de la aplicación.

- `Insecure File Inclusion` podría ser dado que existe a inclusión de archivos inseguros por el uso del include().

- `Stored PHP Code Injection` Como un XSS donde guardé código malicioso a nivel del servidor php que cada vez que entre se va a poder ver la flag. `<?php ?>`

- `Broken Access Control` dado que seguimos usando el admin en este caso para pasar el comentario.

## 5. Resultado final

![alt text](assets/image-29.png)

Se logró obtener las 3 flags del desafío, identificando distintas
vulnerabilidades y comprendiendo cómo al combinarlas podemos
aumentar su impacto.

## 6. Aprendizajes

- Comprendí mejor la diferencia entre la inyección de código del
  lado del cliente y del lado del servidor.
- Aprendí a aprovechar la información que nos brindan los mensajes
  de error para comprender la estructura interna de una aplicación.
- No alcanza con implementar una autenticación si no se validan
  los permisos en cada funcionalidad protegida.
- Comprendí cómo distintas vulnerabilidades pueden complementarse
  entre sí y aumentar su impacto.
- La importancia de investigar y entender cómo funciona la aplicación
  por detrás, en lugar de simplemente probar cosas al azar.
- Desde el punto de vista del desarrollo, comprendí la importancia
  de no confiar en los datos que vienen del usuario ni asumir que
  seguirá el flujo previsto de la aplicación.

## 7. Medidas de prevención

Para ayudar a Cody a que su blog sea más seguro, considero que
debería realizar los siguientes cambios:

- **Code Injection:** tratar los comentarios que envían los usuarios
  únicamente como texto, evitando que puedan ser interpretados
  como código PHP.

- **Broken Access Control:** validar desde el backend que el usuario
  esté autenticado y tenga permisos de administrador antes de
  permitirle acceder a cualquiera de las funcionalidades del panel.

- **Information Disclosure:** evitar desplegar los mensajes de error
  de PHP directamente en la web. Mostrar mensajes genéricos al
  usuario y guardar los detalles técnicos en los logs del servidor.

- **Insecure File Inclusion:** definir una lista de archivos permitidos
  (allowlist), en lugar de utilizar directamente el valor del
  parámetro `page` para determinar qué archivo incluir.

- **Principio de mínimo privilegio:** limitar los permisos de la
  aplicación sobre el sistema de archivos a los estrictamente
  necesarios para su funcionamiento.

## 8. Referencias

- [PHP Include](https://www.php.net/manual/es/function.include.php)
- [TAG <a>](https://www.w3schools.com/tags/tag_a.asp)
- [W3School PHP](https://www.w3schools.com/php/php_syntax.asp)
- [PHP option/info](https://www.php.net/manual/en/ref.info.php)
- [file](https://www.php.net/manual/es/function.file.php)
- [readfile()](https://www.php.net/manual/es/function.readfile.php)
