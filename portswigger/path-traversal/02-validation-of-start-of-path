# File path traversal, validation of start of path

| Información | Detalles |
|---|---|
| Plataforma | PortSwigger |
| Categoría | Path traversal |
| Dificultad | PRACTITIONER |
| Estado | Resuelto |
| Herramientas | Burp Suite |
| Laboratorio | [Enlace al laboratorio](https://portswigger.net/web-security/file-path-traversal/lab-validate-start-of-path) |

## 1. Contexto

Sitio web con vulnerable a path traversal a través de la función de mostrar la imagen de los productos.

## 2. Objetivo

Desplegar el contenido del directorio ```/etc/passwd```.

## 3. Enfoque inicial

La idea es en burpsuite interceptar el get de imagenes y modificar el value para hacer el path traversal, como el propio laboratorio dice, el backend verifica que el inicio apunte al directorio donde está la imagen por lo cual la ruta tiene que llegar hasta el directorio `/images` y de ahí salirnos para atrás y acceder al solicitado eludiendo así la capa de validación.

## 4. Proceso de resolución

![alt text](assets/02/image.png)

La envio al Repeater para modificar los valores

![alt text](assets/02/image-1.png)

En este caso donde debemos de cambiar para eludir la seguridad es el nombre de la imagen en este caso "45.jpg" con el `../../../../../etc/passwd`

![alt text](assets/02/image-2.png)

Como podemos observar pasó la validación y nos trajo el archivo passwd.

## 5. Resultado

![alt text](assets/02/image-3.png)

Como vemos, al recargar el browser el lab queda completo.

## 6. Aprendizajes

- Comprendí que validar únicamente el inicio de una ruta no garantiza que el archivo solicitado pertenezca al directorio permitido.
- Aprendí la importancia de normalizar las rutas antes de validarlas.
- Comprendí que implementar una validación no implica necesariamente eliminar una vulnerabilidad.

