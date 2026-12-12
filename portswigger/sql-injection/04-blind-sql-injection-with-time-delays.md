
# Blind SQL injection with time delays

| Información | Detalles |
|---|---|
| Plataforma | PortSwigger |
| Categoría | SQL injection |
| Dificultad | PRACTITIONER |
| Estado | Solved |
| Herramientas | Burpsuite |
| Laboratorio | [Enlace al laboratorio](https://portswigger.net/web-security/sql-injection/blind/lab-time-delays) |

## 1. Contexto

Las consultas que tira la db a través del backend y lo devuelve a la la web no cambian su performance según si el resultado es correcto o si ocurre un error ya que ambas ocurren de manera sincrónica.

## 2. Objetivo

Modificar a través de la cookie el tiempo de respuesta de la aplicación utilizando así una blind SQL injection, generando una demora de 10 segundos.

## 3. Enfoque inicial

La idea será capturar una request HTTP en burpsuite y mandarla al repeater para modificar el contenido de la cookie hasta lograr interferir en el performance de la db, para esto la idea será utilizar sleep que todos los modelos tienen hasta lograr dar con el que efectivamente retrase la respuesta, porque aparentemente el valor de esta sería utilizada para las consultas SQL.

## 4. Proceso de resolución

Como primer paso intercepto en burpsuite la request HTTP para mandarla al repeater y poder modificar desde ahí la cookie, en este caso no preciso filtros ni otra cosa.

![alt text](assets/04/image-1.png)

En la captura podemos ver la request HTTP que carga la página del lab, como se puede observar en la parte inferior derecha del Inspector vemos el tiempo de respuesta que fue de unos 525m.

Explorando la cheet sheet del propio portswigger encontramos que según el motor cambia la forma de hacer que demore una consulta SQL, con el conocido SLEEP, en este caso basta con ir probando uno a uno hasta que uno funcione, primero probé el de mySQL, el cual es el siguiente:

```SLEEP(10)```

![alt text](assets/04/image-3.png)

Como vemos no reconoció directamente la sintaxis que le pasé y  como no modifiqué la cookie me devolvió la página web de todas formas.

Como segúndo por ser los más conocidos fui por el postgreSQL para el cual el código es:

```pg_sleep(10)```

![alt text](assets/04/image-4.png)

En este caso al modificar y enviar la sintaxis de este motor si funcionó correctamente e hizo efectivamente el sleep, se ve claramente en la esquina derecha como le llevó 30.000m

Como lo que pide son 10.000m modificaré el tiempo de espera del sleep para conseguir el resultado esperado.

## 5. Resultado

![alt text](assets/04/image-5.png)

Como vemos basta con reducir el tiempo del sleep para que se aproxime al solicitado del ejercicio para que efectivamente nos lo de como solucionado.

## 6. Aprendizajes

- El aprendizaje prinicpal es el hecho de que la SQL Injection no solo va a través de los parámetros de un filtro sino que puede existir la vulnerabilidad en otros tipos, como el de la cookie en este caso por que está incluida en una consulta SQL que corre por detrás.

## 7. Referencias

- [Cheet sheet](https://portswigger.net/web-security/sql-injection/cheat-sheet)
