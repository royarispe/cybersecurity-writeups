# Nombre del laboratorio

| Información | Detalles |
|---|---|
| Plataforma | PortSwigger |
| Categoría | Path traversal |
| Dificultad | PRACTITIONER |
| Estado | Resuelto |
| Herramientas | Burp Suite |
| Laboratorio | [Enlace al laboratorio](https://portswigger.net/web-security/os-command-injection/lab-blind-output-redirection) |

## 1. Contexto

Aplicación que cuenta con una vulnerabilidad en el display de las imágenes de los productos.

## 2. Objetivo

Mostrar en pantalla el contenido de archivo `/etc/passwd`

## 3. Enfoque inicial

Utilizar la funcionalidad mencionada e interceptarla en burpsuite para poder modificar los parámetros que se envían para lograr el ataque.

## 4. Proceso de resolución

![alt text](assets/03/image.png)

![alt text](assets/03/image-1.png)

Al probar el mismo tipo de ataque vemos que no funciona, tiene sentido porque como dice el propio lab se realiza una eliminación de repetidos pero de forma no recursiva por lo cual lo que debemos aprovechar es este punto, en vez de pasar dos puntos y que quede en 1 y de error de `/../ -> /./` probemos `/.../.../`

![alt text](assets/03/image-2.png)

Faltó duplicar los `/` para que no se eliminen.

`//...//...//...//...//...//etc/passwd`

![alt text](assets/03/image-3.png)

Hizo falta agregar el doble de cada cosa que se necesita para movernos, efectivamente había duplicado los `/` pero no los `..`

![alt text](assets/03/image-4.png)

## 5. Resultado

![alt text](assets/03/image-5.png)

Como vemos efectivamente el lab quedó completo.

## 6. Aprendizajes

-  Comprendí la diferencia entre un filtrado recursivo y uno no recursivo.
- Aprendí que eliminar secuencias consideradas peligrosas no garantiza que la ruta resultante sea segura.
- Comprendí que una misma vulnerabilidad puede presentar diferentes mecanismos de protección, por lo que no siempre funciona la misma técnica.
- Identifiqué la importancia de normalizar las rutas y validar que el archivo solicitado pertenezca al directorio autorizado.

