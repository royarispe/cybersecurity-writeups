
# SQL injection vulnerability allowing login bypass

| Información | Detalles |
|---|---|
| Plataforma | PortSwigger |
| Categoría | SQL injection |
| Dificultad | APPRENTICE |
| Estado | Solved |
| Herramientas | Burpsuite |
| Laboratorio | [Enlace al laboratorio](https://portswigger.net/web-security/sql-injection/lab-login-bypass) |

## 1. Contexto

La aplicación web es vulnerable a SQL Injection através de la función del login.

## 2. Objetivo

lograr aprovechar la vulnerabilidad para logearnos con el usuario: ```administrator```

## 3. Enfoque inicial

Dado que en esta oportunidad la pista es que la vulnerabilidad está en la función del login, lo que conviene es interceptar con burpsuite la request que envía la web al momento de logear para ver qué parámetros lleva y de esa forma ver cómo y dónde poder comenzar a probar el código SQL para alcanzar el objetivo.

## 4. Proceso de resolución

Para comenzar a analizar lo que hice fue abrir en el browser de burpsuite la web del laboratorio, ir a la opción "My account" y al encontrarme con el formulario de login enviar dos credenciales de prueba para generar la request y poder analizarla, envíe como usuer: "prueba" y como password: "1234"

![alt text](assets/02/image.png)

Todo esto lo podemos observar en la request vista en el HTTP history, en la primera linea podemos ver que se hace un ```POST``` a la ruta ```/login``` cosa que no nos brinda mucha información, pero lo que si llama es ver en la última linea la siguiente información:

![alt text](assets/02/image-1.png)

Como podemos observar al final se encuentra una "falsificación de solicitud entre sitios" lo que se conoce en inglés como Cross-Site Request Forgery, pero en este caso no utilizaré dado que lo que buscamos es alterar la consulta a la base de datos no explotar esa otra vulnerabilidad.

Para seguir este camino, el enfoque que pienso es similar al anterior, donde la idea acá es que suponemos que la db lo que hace al momento de recibir las credenciales es la siguiente consulta:

```SELECT * FROM users WHERE username = 'prueba' AND password = '1234'```

Pero vemos por el error que al menos alguno de estos dos parámetros enviados es incorrecto.

Por la letra vemos que si existe un usuario "administrator" por lo cual la idea sería quitar el AND que valida la contraseña para de esa forma obtener las credenciales al machear el nombre de usuario, para probar esto enviamos lo siguiente:

```administrator'--``` 

Utilizamos el user conocido, cerramos la cadena y decimos que todo lo que sigue detrás es un comentario con ```--``` por lo cual no debe realizarse nada con ello


## 5. Resultado

![alt text](assets/02/image-2.png)

Como podemos observar efectivamente logueamos con el usuario administrator y nos da la opción de asociar el mismo a un email nuestro.

## 6. Aprendizajes

- Un detalle nuevo es que al ser algo gráfico y no tener los parámetros específicamente en la url sino que se envían a través del body no pude modificarlo a través de la request del burpsuite como en el caso anterior, por lo cual opté por llenar los datos directamente en el formulario del browser, enviando el usuario escrito anteriormente.
- Como segundo particularidad, a pesar de comentar todo lo que sigue eso no elude la validación que tiene el formulario, por lo cual tuve que completar el campo de password de todas formas, en este caso usé la misma credencial de prueba "1234", aunque esto es algo arbitrario dado que al momento de la consulta sería parte del comentario final lo cual no generó ningun inconveniente a la resolución del laboratorio.

## 7. Referencias

- [SQL Injection](https://portswigger.net/web-security/sql-injection)
