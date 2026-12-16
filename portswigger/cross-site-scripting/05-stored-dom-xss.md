# Stored DOM XSS

| Información | Detalles |
|---|---|
| Plataforma | PortSwigger |
| Categoría | Cross-site scripting |
| Dificultad | PRACTITIONER |
| Estado | Solved |
| Herramientas | Burpsuite |
| Laboratorio | [Enlace al laboratorio](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-dom-xss-stored) |

## 1. Contexto

Aplicación con una vulnerabilidad en la función de comentarios del blog.

## 2. Objetivo

Disparar una función `alert()`.

## 3. Enfoque inicial

Interceptar en el burpsuite la request que envía la funcionalidad vulnerable.

## 4. Proceso de resolución

![alt text](assets/05/image.png)

La lógica detrás de este laboratorio es que los comentarios que enviamos se guardan en el servidor, pero la clave está en que al desplegarlo, lo trae desde donde está almacenado, por lo cual en ese momento en que se carga en el DOM es donde tenemos que realizar el ataque, lo que tiene como validación para que eso no ocurra es que 'sanitiza' eso que viene utilizando la funcionalidad de JavaScript para un string, 'replace()', que remplaza las coincidencias según los argumentos que le ponés, pero sola primera aparición de estas.

La solución está en enviar unos trampa `<>` seguido del que dispara la alert verdadermaente, que como en casos anteriores usaré la `<img>` que es la más sencilla de usar por cómodidad.

El comentario que haré será `<><img src=1 onerror=alert(1)>`

Envié el `POST` que guarda el comentario al repeater y modifico el value del `comment`:

![alt text](assets/05/image-1.png)

![alt text](assets/05/image-2.png)

Vamos al browser y le damos a 'volver al blog'

## 5. Resultado

![alt text](assets/05/image-3.png)

Como podemos ver el laboratorio queda resuelto.

## 6. Aprendizajes

- Comprendí que en Stored DOM XSS, el contenido queda almacenado y se interpreta de forma insegura al incorporarlo al DOM. (por esto volvemos al blog donde se renderiza el comentario)
- No alcanza con implementar una sanitización si esta no contempla correctamente todos los casos posibles.
- Desde el punto de vista del desarrollo, es importante comprender el comportamiento de las funciones que utilizamos para implementar mecanismos de seguridad.
