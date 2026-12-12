# DOM XSS in AngularJS expression with angle brackets and double quotes HTML-encoded

| Información | Detalles |
|---|---|
| Plataforma | PortSwigger |
| Categoría | Cross-site scripting |
| Dificultad | PRACTITIONER |
| Estado | Solved |
| Herramientas | Burpsuite |
| Laboratorio | [Enlace al laboratorio](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-angularjs-expression) |

## 1. Contexto

Un sitio web con AngularJS con una vulnerabilidad al XSS a través del search, la famosa librería escanea todos los nodos HTML que tienen el atributo ```ng-app``` , al agregar esto al código HTML se puede llegar a ejecutar expresiones de JavaScript con dobles ```{{ }}``` 


## 2. Objetivo

Ejecutar un XSS que ejecute una expresión de AngularJS que llame a la función ```alert()```

## 3. Enfoque inicial

Interceptar con burpsuite la request que se envía al hacer un search para buscar cómo hacer que AngularJS termine ejecutando la alert() function, para esto también necesitaré leer sobre esta característica de AngularJS para saber qué es lo que tengo que buscar y dónde hacer énfasis.

## 4. Proceso de resolución

### Investigación

Para esto utilizo la conocida [W3School ng-app](https://www.w3schools.com/angularjs/ng_ng-app.asp).

Del análisis de dicho sitio nos dice que toda aplicación con AngularJS tiene un ```root element``` identificado por el atributo mencionado para resolver este ejercicio, lo que se encuentre dentro de este será ejecutado, ya que puede contener código de AngularJS, en caso de existir más de un elemento con dicho atributo correrá el primero en orden decendente.

![alt text](assets/03/image.png)

Como sigueinte paso, siguiendo el propio título del lab voy a leer sobre las [AngularJS Expresion](https://www.w3schools.com/angularjs/angularjs_expressions.asp) para saber qué es lo que preciso utilizar exactamente.

Es por esto que necesitaremos de alguna forma incluir dentro del body que contiene el ```ng-app``` una expresión que contenga la function alert() {{ alert() }}.

Continuando con el análisis damos con que eso ya ocurre, dado que al buscar a través del search un 3 este aparece dentro de un ```<h1>``` en el HTML dentro del body con el atributo ```ng-app```

![alt text](assets/03/image-1.png)

Probemos ahora enviar expresiones, ante las siguientes pruebas ninguna de estas funciona: 

![alt text](assets/03/image-2.png)

![alt text](assets/03/image-3.png)

La idea es volver a hacer pruebas más sencillas, primero comprobar que lo que está dentro del body utilizando la expresión con ``` {{ }} ``` efectivamente se ejecuta

![alt text](assets/03/image-4.png)

Podemos observar que envie ```{{ 12 + 12 }}`` pero en pantalla se despliega:

![alt text](assets/03/image-5.png)

Efectivamente se realizó la operación colocada en la expresión.

Entonces ahora la pregutna es cómo hago para que angularJS ejecute una función de JS, sabemos que al menos no existe entre sus opciones dado que si llamamos directamente a la misma no se ejecuta, esto ocurre dado que el evaluador de AngularJS no cuenta dentro de su scope la función nativa alert() que si está disponible en el objeto general de JS nativo que corre por ejemplo en la consola del inspeccionar, cosa que vemos a continuación en la siguiente foto:

![alt text](assets/03/image-6.png)

La pregunta es cómo hago para que exista en en scope de angular la función alert() que necesito para resolver el lab.

Para esto busco alrededor de la idea de Angular Function, Angular Method, [Angular Scope methods](https://docs.angularjs.org/guide/scope) para saber que cosas si puedo utilizar dentro de la expresión para que si me entienda y ejecute algo para ver si dentro de ese algo si existe el contexto global de JS y efectivamente correr la función que necesito.

![alt text](assets/03/image-7.png)

Como vemos no basta llamar alert() dentro de un $watch dado que este espera un montón de otras cosas por el trabajo que suele utilizar, entonces acá para lo que quiero aprovechar esto es que como toda función cuenta con un constructor y leyendo el inicio de [Function() constructor](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/Function) nos dice "Calling the constructor directly can create functions dynamically" entonces vamos a llamar al constructor del ```$watch``` que si existe en el scope que ejecuta lo que se encuentre dentro del doble corchete y llamando a su constructor utilizamos dentro la función alert(), y como esta es una función no basta con crear la función dinámica con ```$watch.constructor('alert()')``` sino que hay que agregarle al final ```()``` para que lo llame (ejecute).

![alt text](assets/03/image-8.png)

![alt text](assets/03/image-9.png)

## 5. Resultado

![alt text](assets/03/image-10.png)

El laboratorio queda resuelto, utilizando el constructor del watch que existe en el scope del evaluador de angularJS que recorre el root element logramos salirnos de este scope acotado y por utilizar el global de JS donde encotramos alert(), la creamos dinámicamente y la ejecutamos.

## 6. Aprendizajes

- Scopes de evaluadores, hay que tener muy presente dónde estoy corriendo código, que entiende ese lugar y ver formas de escapar de ahí o de entrar como en este caso funciones de fuera para que se ejecute cosas inesperadas.
- Refresqué la idea de una función, su contructor, aprendí que se puede utilizar este para crear funciones dinámicamente, lo que es altamente aprovechable a la hora de buscar comportamientos no esperados por los desarrolladores.

## 7. Referencias

- [Documentación AngularJS, scope](https://docs.angularjs.org/api/ng/type/$rootScope.Scope#$watch)
- [Function constructor](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/Function)
