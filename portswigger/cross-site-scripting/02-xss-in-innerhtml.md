# DOM XSS in innerHTML sink using source location.search

| Información | Detalles |
|---|---|
| Plataforma | PortSwigger |
| Categoría | Cross-site scripting |
| Dificultad | APPRENTICE |
| Estado | Solved |
| Herramientas | Burpsuite |
| Laboratorio | [Enlace al laboratorio](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-innerhtml-sink) |

## 1. Contexto

En este caso la web cuenta con una vulnerabilidad a XSS a traves del DOM dado que construye el mismo utilizando un ```inner.HTML```.

## 2. Objetivo

Levantar una function alert() aprovechando la construcción del DOM con ese inner.HTML.

## 3. Enfoque inicial

Primero la búsqueda es reconocer dónde se genera ese DOM a partir del inner.HTML ya que es desde ahí que se puede ingresar el XSS en este caso disparar la alert.

## 4. Proceso de resolución

Primero reviso qué hay en el HTML inicial al moemnto de ingresar a la web.

![alt text](assets/02/image.png)

Dentro de la misma no encuentro nada que muestre esa construcción con inner.HTML, por lo cual como siguiente paso la idea es enviar algo a través del search para ver la response de ese endpoint.

![alt text](assets/02/image-1.png)

Como vemos en esta oportunidad al observar dentro del HTML de la response encontramos uan sección ```<script></script>``` 

![alt text](assets/02/image-2.png)

Es exactamente ahí dentro donde extrae lo que escribimos en el search y modifica el HTML existente haciendo uso del inner.HTML, la idea es explorar qué cosas puedo escribir que cargue el DOM y dispare la alerta.

Como primera tentación la idea es enviar directamente la alerta para ver si se ejecuta.

![alt text](assets/02/image-3.png)

Lo que vemos es que efectivamente se carga en el DOM nuestra etiqueta ```<script>```

![alt text](assets/02/image-4.png)

Pero como vemos que esté ahí no hace que se ejecute, por lo cual necesitamos algo que al intentar cargarse dispare como consecuencia la alerta, revisando en w3shool, específicamente en apartado de 'HTML Events' se me ocurrió probar con un button, utilizando el evento de [onclick](https://www.w3schools.com/jsref/event_onclick.asp), para esto es un poco rebuscado dado que al darle buscar tengo que enviar tanto el elemento button para que se genere el botón en el DOM y un script con la función dentro a la cuál llamo al clickear con el alert dentro.

![alt text](assets/02/image-5.png)

![alt text](assets/02/image-6.png)

De todas formas esto no funcionó dado que agregó el script al DOM pero nunca se ejecutó y es por esto que al clickear el botón no tiene vida, por lo cual explorando más opciones encontré el evento [onError](https://www.w3schools.com/jsref/event_onerror.asp) al cargar una <img> a partir de esto la idea ahora sería mandar a insertar una <img> que calaramente no existe para de esta froma en ese momento disparar el onError y triggerear la alert.

![alt text](assets/02/image-8.png)

## 5. Resultado

![alt text](assets/02/image-7.png)

![alt text](assets/02/image-9.png)

Como podemos observar la alert fue ahora si correctamente disparada y el laboratorio fue completado.

## 6. Aprendizajes

- Utilización de HTML Events para disparar scripts no esperados, utilizando elementos propios como una <img> en este caso.

## 7. Referencias

- [HTML DOM Events](https://www.w3schools.com/jsref/dom_obj_event.asp)

