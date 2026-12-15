# Exploiting an API endpoint using documentation

| Información | Detalles |
|---|---|
| Plataforma | PortSwigger |
| Categoría | API testing |
| Dificultad | APPRENTICE |
| Estado | Solved |
| Herramientas | Burpsuite |
| Laboratorio | [Enlace al laboratorio](https://portswigger.net/web-security/api-testing/lab-exploiting-api-endpoint-using-documentation) |

## 1. Contexto

Una API para explorar e investigar cómo interactuar con la documentación.

## 2. Objetivo

Eliminar a carlos desde la documentación interactiva.

## 3. Enfoque inicial

Loguear con las credenciales y modificar el PATH para ver cómo se comporta la API en busca de la parte interactiva.

## 4. Proceso de resolución

![alt text](assets/01/image.png)

Logeamos con las credenciales proporcionadas.

![alt text](assets/01/image-1.png)

Actualizo el email para observar en burpsuite todas las interacciones, request y response interceptadas.

![alt text](assets/01/image-2.png)

De todas las que se observan en la request con el PATCH encontramos una ruta /api, la idea es ir eliminando directorios para ver qué ocurre, para esto la enviamos al repeater y vamos modificando.

![alt text](assets/01/image-3.png)

![alt text](assets/01/image-4.png)

`/api` devolvió Found.

![alt text](assets/01/image-5.png)

![alt text](assets/01/image-6.png)

![alt text](assets/01/image-7.png)

![alt text](assets/01/image-8.png)

## 5. Resultado

![alt text](assets/01/image-9.png)

Así se logró explorando las rutas de la API dar con la herramienta interna y borrar incluso al usuario solicitado.

## 6. Aprendizajes

- Comprendí la importancia de la documentación de una API para conocer sus funcionalidades y los métodos HTTP disponibles.
- Aprendí que una API puede ofrecer funcionalidades que no están disponibles desde la interfaz gráfica de la aplicación.
- Comprendí que los controles de acceso deben implementarse en el backend, independientemente de las funcionalidades expuestas en el frontend.
