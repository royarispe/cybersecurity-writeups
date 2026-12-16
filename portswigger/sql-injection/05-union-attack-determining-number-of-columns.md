# SQL injection UNION attack, determining the number of columns returned by the query

| Información | Detalles |
|---|---|
| Plataforma | PortSwigger |
| Categoría | SQL injection |
| Dificultad | PRACTITIONER |
| Estado | Solved |
| Herramientas | Burpsuite |
| Laboratorio | [Enlace al laboratorio](https://portswigger.net/web-security/sql-injection/union-attacks/lab-determine-number-of-columns?utm_source=chatgpt.com) |

## 1. Contexto

Aplicación con una vulnerabilidad a través del filtro de productos.

## 2. Objetivo

Determinar el número de columnas que trae la query en la response.

## 3. Enfoque inicial

Interceptar en burpsuite la funcionalidad de filtrar productos para enviar la request al repeater y generar las pruebas hasta dar con la solución.

## 4. Proceso de resolución

![alt text](assets/05/image.png)

![alt text](assets/05/image-1.png)

Como nos pide el lab, la idea es usar `UNION` para esto, la idea entonces es cerrar el `SELECT con WHERE` que viene para filtrar las categorías, y concatenar `+` el `UNION` con un nuevo `SELECT` para ir probando, sabemos que nos dará error hasta que demos con el numero exacto de columnas, como no sabemos que contienen dentro lo más sencillo es utilizar el `NULL` para ir explorando, agregando uno en cada envio de la response hasta dar con el total de columnas, lo que sería que no traiga un 500. (Cerramos con `--` para que todo lo que haya post nuestra inyección quede comentado).

![alt text](assets/05/image-3.png)

Utilizamos `,` entre los `NULL` ya que son columans de una tabla no lenguaje SQL.

![alt text](assets/05/image-4.png)

Como vemos, el número de columnas que devuelve son 3 dado que dejó de dar error, obtenemos el 200.

## 5. Resultado

![alt text](assets/05/image-5.png)

El laboratorio fue completado correctamente.

## 6. Aprendizajes

- Comprendí que para utilizar `UNION` ambas consultas deben devolver la misma cantidad de columnas y tener tipos de datos compatibles.
- Comprendí mejor cómo funciona `NULL` dentro de una consulta SQL.
- Los errores que devuelve una aplicación pueden proporcionar información sobre la estructura de las consultas que se ejecutan en el backend.
