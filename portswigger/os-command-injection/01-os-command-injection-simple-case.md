# OS command injection, simple case

| Información | Detalles |
|---|---|
| Plataforma | PortSwigger |
| Categoría | OS command injection |
| Dificultad | APPRENTICE |
| Estado | Solved |
| Herramientas | Burpsuite |
| Laboratorio | [Enlace al laboratorio](https://portswigger.net/web-security/os-command-injection/lab-simple) |

## 1. Contexto

Sitio web de productos vulnerable a OS command injection a través del stock checker.

## 2. Objetivo

Determinar el nombre del usuario ejecutando el comando `whoami`

## 3. Enfoque inicial

Interceptar la request que envía el stock checker y modificar el parámetro que envía para lograr ejecutar el `whoami`

## 4. Proceso de resolución

![alt text](assets/01/image-1.png)

![alt text](assets/01/image.png)

Lo que hacemos en este caso es modificar el `storeID` dado que es el parámetro que utiliza la funcionalidad vulnerable, ya que la búsqueda del producto ya fue utilizado antes.

![alt text](assets/01/image-2.png)

Lo que hacemos es utilizar una pipe , operador del OS, para concatenar la salida del comando anterior con este nuevo que me interesa utilizar.

![alt text](assets/01/image-4.png)

## 5. Resultado

![alt text](assets/01/image-3.png)

Como vemos el laboratorio fue completado correctamente, el usuario que utiliza en este momento es `peter-YOGLIP`

## 6. Aprendizajes

- Utilizar el operador pipe (`|`) en la shell del sistema operativo.
- Aprendí a diferenciar la ejecución de comandos del sistema operativo del procesamiento habitual de los parámetros HTTP.
- Comprendí el riesgo de incorporar datos proporcionados por el usuario directamente en comandos del sistema y la importancia de evitar esta práctica.

