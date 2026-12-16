# Reflected XSS in canonical link tag

| Información | Detalles |
|---|---|
| Plataforma | PortSwigger |
| Categoría | Cross-site scripting |
| Dificultad | PRACTITIONER |
| Estado | Solved |
| Herramientas | Burpsuite |
| Laboratorio | [Enlace al laboratorio](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-canonical-link-tag) |

## 1. Contexto

Sitio web con la exstencia de la etiqueta de enlace canónico.

```<link rel="canonical" href="...">```

## 2. Objetivo

La idea es lograr disparar la función alert() de la etiqueta canónica.

## 3. Enfoque inicial

Para comenzar sabemos a través de donde tenemos que hacer el ataque que es la etiqueta canónica, como primer paso una investigación rápida de qué es esta, basta con googlearlo para una pronta respuesta

![alt text](assets/04/image.png)

Debajo de la búsqueda tenemos unos puntos claves:

![alt text](assets/04/image-1.png)

A partir de esto se ve claramente que la idea es inyectar el XSS en la URL ya que al tener esta etiqueta de todas formas se renderizará la página dado que es el resultado más probale, más conocido, solo que entrará cualquier atributo que coloquemos allí.

## 4. Proceso de resolución

La idea es ver que pasa cuando modifico la URL

![alt text](assets/04/image-2.png)

Con un string extra sin nada más no renderiza la web.

Entonces para refrescar conceptos e investigar de que formas puedo pasar cosas por la URL fui a leer directamente en [MDN](https://developer.mozilla.org/es/docs/Learn_web_development/Howto/Web_mechanics/What_is_a_URL)

Dentro hay una sección que explica que podemos pasar parámetros adicionales al servidor utilizando ```?```, probemos enviar el hola como un parámetro sin más a ver si funciona.

![alt text](assets/04/image-3.png)

Ahora si efectivamente la página renderiza, ahora conectamos esto con la pista de que tenemos que usar algún atributo para lograr disparar la alert().

Lo más conocido es el onClick() así que habría que probar por ahí, pero es verdad que la pregunta es, dónde clickeamos? ya que no va a un elemento, entonces abría que buscar algo más que pueda hacer sin intentar insertar un elemento nuevo al DOM.

Para esto reutilizando la fuente anterior busqué dentro el apartado de [Atributos JS](https://developer.mozilla.org/es/docs/Web/HTML/Reference/Global_attributes) para entender un poco más que opciones tengo aunque por la pista del laboratorio estoy en busca de algo referido a resionar teclas.

Dentro de esto tenemos [acceskey](https://developer.mozilla.org/es/docs/Web/HTML/Reference/Global_attributes/accesskey)

Ahora sabemos que acceskey es un atributo a utilizar, este remplaza la necesidad de tener un elemento clickeable, bastaría con decir que al utilizar el atajo para una tecla específica dispare la alert().

```?accesskey='x'onclick('alert()')```

![alt text](assets/04/image-4.png)

El problema está en que todo lo que coloco como parametros extra para el servidor quedan contenidos por la ' dentro del ```href``` que se carga como canonical, entonces falta utilizar la comilla simple para que los atributos se escapen de este y puedan tener vida.

``` ?'accesskey='x'onclick('alert()')' ```

![alt text](assets/04/image-5.png)

Como vemos ahora si escapamos de esa etiqueta, al revisar por qué no funcionaba me di cuenta que estaba utilizando mal el onclick dado que hay que simplemente igualarle osea referenciar la función que queremos que dispare.

``` ?'accesskey='x'onclick='alert() ```

## 5. Resultado

![alt text](assets/04/image-6.png)

Como vemos ahora si está correcto el XSS, se puede ver en el ```<head>``` de la pagina por la clave de colores como diferencia los atributos de los valores/funciones asignadas.

## 6. Aprendizajes

- Construcción de una URL y partes de la misma así como la posibilidad de envio de parámetros.
- Razonar el salirse de las "" de los atributos y seguir el orden pensando en qué componente o etiqueta pasa a formar parte luego.
- Atributos Globales que podemos utilizar en busca de acciones no esperadas por los desarrolladores.

## 7. Referencias

- [MDN URL](https://developer.mozilla.org/es/docs/Learn_web_development/Howto/Web_mechanics/What_is_a_URL)
- [Atributos JS](https://developer.mozilla.org/es/docs/Web/HTML/Reference/Global_attributes)
- [acceskey](https://developer.mozilla.org/es/docs/Web/HTML/Reference/Global_attributes/accesskey)


