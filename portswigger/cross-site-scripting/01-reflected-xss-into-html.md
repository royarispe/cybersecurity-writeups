# Reflected XSS into HTML context with nothing encoded

| Información | Detalles |
|---|---|
| Plataforma | PortSwigger |
| Categoría | Cross-site scripting |
| Dificultad | APPRENTICE |
| Estado | Solved |
| Herramientas | Burpsuite |
| Laboratorio | [Enlace al laboratorio](https://portswigger.net/web-security/cross-site-scripting/reflected/lab-html-context-nothing-encoded) |

## 1. Contexto

Un sitio web el cual tiene un search vulnerable a un reflected XSS.

## 2. Objetivo

Realizar através del buscador un XSS que haga saltar una función ```alert```

## 3. Enfoque inicial

La idea es a través de burpsuite interceptar la request que envía el buscador, enviarla al repeater ya que ahí se encuentra lo que tenemos que modificar para probar nuestro ataque e investigar de que forma se llama y utiliza la función que nos solicita utilizar, generalmente es un alert('hola').

## 4. Proceso de resolución

![alt text](assets/01/image.png)

Como primer tiro, mando la función por el buscador, es lógico que no haga nada y busque eso como texto ya que es lo que recibe en el campo. recordando lo visto en desarrollo web, el html no ejecuta código, para lograr eso si queríamos hacerlo directo en el html era utilizando la etiqueta ```<script></script>``` y dentro de ella ahí si utilizar la función.

En esta segunda prueba envío dentro del buscador:

![alt text](assets/01/image-1.png)

Cómo podemos ver al modificar en el repeater del burpsuit no tiró fallo, pero tampoco permitió saltar la alerta, por eso antes de descartarlo envié el mismo texto a través del browser.

![alt text](assets/01/image-2.png)

Al momento de enviarlo directamente en el componente del buscador si corre la función y nos salta la alert de forma correcta.

## 5. Resultado

![alt text](assets/01/image-3.png)

Al darle al ok carga la web del laboratorio con el mensaje de resuelto.

## 6. Aprendizajes

- La idea del XSS de enviar Javascript malicioso que se ejecute en el browser del user logrando ejecutar distintas funciones llegando a cosas tan críticas como extraer data del mismo.

## 7. Referencias

- [Portswigger XSS](https://portswigger.net/web-security/cross-site-scripting#what-is-cross-site-scripting-xss)
