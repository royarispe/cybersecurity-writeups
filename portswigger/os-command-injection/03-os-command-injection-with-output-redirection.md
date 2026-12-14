# Blind OS command injection with output redirection

| Información | Detalles |
|---|---|
| Plataforma | PortSwigger |
| Categoría | OS command injection |
| Dificultad | PRACTITIONER |
| Estado | Solved |
| Herramientas | Burpsuite |
| Laboratorio | [Enlace al laboratorio](https://portswigger.net/web-security/os-command-injection/lab-blind-output-redirection) |

## 1. Contexto

La aplicación presenta una vulnerabilidad de Blind OS Command Injection en la funcionalidad de envío de feedback. A diferencia del caso simple, la salida de los comandos ejecutados no se devuelve directamente en la respuesta HTTP.

## 2. Objetivo

Ejecutar el comando `whoami` y recuperar el resultado de su ejecución.

## 3. Enfoque inicial

Dado que la aplicación no devuelve directamente la salida de los comandos, el enfoque se centrará en comprender la redirección de salida en la shell y su relación con los permisos de escritura del sistema de archivos.

El enunciado proporciona información sobre un directorio con permisos de escritura, lo que resulta relevante para comprender el escenario planteado.

## 4. Proceso de resolución

![alt text](assets/03/image.png)

Lo primero que hacemos es seguir el flujo de la aplicación hasta obtener las request que necesitamos, primero al igual que en un caso anterior la feedback function para modificar el email para utilizar los permisos que tenemos de escritura para guardar el resultado del ```whoami``` que necesitamos en la ubicación de las imágenes para luego utilizar la función que busca y despliega las mismas para desplegar el resultado.

![alt text](assets/03/image-1.png)

Desde el repeater modificamos el submit feedback para guardar el resultado del whoami en el archivo.

![alt text](assets/03/image-2.png)

En este caso lo que hacemos es que la función para el display de las imágenes obtenga y muestre el archivo que creamos en el caso anterior.

## 5. Resultado

![alt text](assets/03/image-3.png)

Como vemos, obtuvimos el nombre del user: `peter-lscUgA`.

![alt text](assets/03/image-4.png)

El laboratorio queda completo

## 6. Aprendizajes

- Comprendí que una vulnerabilidad Blind OS Command Injection puede existir aunque la salida del comando no sea visible en la respuesta HTTP.
- Aprendí cómo funciona la redirección de la salida estándar de un comando hacia un archivo.
- Comprendí la importancia de los permisos de escritura y lectura en el sistema de archivos.
- Identifiqué el riesgo de que una aplicación tenga permisos de escritura sobre directorios cuyo contenido se expone públicamente a través de la web.
