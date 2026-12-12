# SQL injection vulnerability in WHERE clause allowing retrieval of hidden data

| Información | Detalles |
|---|---|
| Plataforma | PortSwigger |
| Categoría | SQL injection |
| Dificultad | APPRENTICE |
| Estado | Solved |
| Herramientas | Burpsuite |
| Laboratorio | [Enlace al laboratorio](https://portswigger.net/web-security/sql-injection/lab-retrieve-hidden-data) |

## 1. Contexto

Se brinda una web con una vulnerabilidad a través del filtro por categoría en la búsqueda de los productos.

## 2. Objetivo

El objetivo es lograr a través de una inyección SQL mostarar por pantalla productos aún no lanzados.

## 3. Enfoque inicial

Para lograr esto la pista que se nos da es cómo funciona la query que se utiliza para filtrar los productos que se muestran en pantalla, la misma es la siguiente:

```
SELECT * FROM products WHERE category = 'Gifts' AND released = 1
```

Por todo esto la idea es ingresar el SQL malicioso donde se encuentra el filtro 'gifts' en este caso.

Una de las primeras pistas es que la base de datos lo que busca es machear una categoría y generar un true para que la búsqueda retorne algo y eliminar la condición de que sean solo los lanzados para cunplir la consigna.


## 4. Proceso de resolución

Como primer paso lo que hago es ir dentro de proxy a la parte de HTTP history y abrir el browser integrado de burpsuite para poder registrar todas las peticiones/request que ocurren al entrar a la web, específicamente buscar la que genera la búsqueda por filtros.

![alt text](assets/01/image.png)

Una vez detectada, para realizar las pruebas hasta dar con la inyección la envío al Repeater del burpsuite para poder realizar la misma las veces que sean necesarias (envío desde ahí y veo en el render de la response la página web del lab)

![alt text](assets/01/image-1.png)

Para esto lo que usamos es el clásico, ```'+OR+1=1--``` lo que forzamos con esto a la db es que traiga todos los productos sin evaluar la categoría porque ```'``` cerramos ese string pero que evalue si 1=1 cosa que siempre dará true y al tener un OR basta que machee una categoría o se cumpla esta condición y para sacar todo lo que venía luego que era solo desplegar los productos lanzados lo que hacemos es mandarle al motor ```--``` lo cual comenta todo lo que sigue a partir de los guiones.

![alt text](assets/01/image-2.png)

De est forma como podemos observar se desplegan todos los productos, inclusive los no lanzados, que se encontraban ocultos previamente.


## 5. Resultado

![alt text](assets/01/image-3.png)

Como podemos ver al volver al browser del burpsuite ya contamos con el mensaje de que el lab ha sido resulto correctamente tras lograr desplegar productos que no deberíamos de poder ver.

## 6. Aprendizajes

La dificultades inicial ha sido el poder usar bien la herramienta de burpsite, sobre todo entender cómo modifico los parámetros y donde es correcto que escriba la inyección ya que al comienzo por probar tenía la tentación constante de enviar los valores de pruebas a través del URL encoder lo que me causaba problemas porque se terminaba enviando eso en la consulta y generaba un internal error.

![alt text](assets/01/image-4.png)

## 7. Referencias

- [SQL Injection](https://portswigger.net/web-security/sql-injection)
