# Method-based access control can be circumvented

| Información | Detalles |
|---|---|
| Plataforma | PortSwigger |
| Categoría | Access control |
| Dificultad | PRACTITIONER |
| Estado | Solved |
| Herramientas | Burpsuite |
| Laboratorio | [Enlace al laboratorio](https://portswigger.net/web-security/access-control/lab-method-based-access-control-can-be-circumvented) |

## 1. Contexto

Una aplicación que controla el acceso a través de los metodos del `HTTP` de las request.

## 2. Objetivo

Hacer el user `wiener:peter` administrador.

## 3. Enfoque inicial

Logear con las credenciales de pruebas `administrator:admin` para familiarizarnos con el panel para ver qué cambiar en la request que lleve al usuario común para hacerlo administrador.a

## 4. Proceso de resolución

![alt text](assets/02/image.png)

![alt text](assets/02/image-1.png)

![alt text](assets/02/image-2.png)

Hacemos admin a carlos para ver cómo lo hace en la request para lograr reutilizarlo para darle a nuestro usuario el nivel de admin.

![alt text](assets/02/image-3.png)

Lo envío al repeater para poder reutilizar la forma en que upgradea el user, como podemos ver usa `action=upgrade`

![alt text](assets/02/image-4.png)

Logeamos con el usuario, y estando en el la idea es utilizar la cookie que tiene la info de la sesión del usuario en el que estoy con la request de upgrade del rango.

![alt text](assets/02/image-5.png)

![alt text](assets/02/image-6.png)

Nos dice que no estamos autorizados pero recordemos que el lab nos decía que el control era dependiente del método HTTP, así que veamos cómo cambiar eso.

![alt text](assets/02/image-7.png)

![alt text](assets/02/image-8.png)

Al usar esa opción del Burp nos formatea todo directamente, lo que si vemos es que necesitamos poner a nuestro usuario que queremos subir.

![alt text](assets/02/image-9.png)

## 5. Resultado

![alt text](assets/02/image-10.png)

![alt text](assets/02/image-11.png)

Al actualizar la página ya nos despliega el panel del administrador.

## 6. Aprendizajes

- Usar la opción de burp para cambiar el método, facilita todo ya que te formatea toda la request como corresponde.
- No alcanza con controlar el acceso a un endpoint para un único método HTTP, sino que es necesario contemplar todos los métodos que admite.
- Que un usuario esté autenticado no significa que tenga permisos para realizar cualquier acción dentro de la aplicación.
- Desde el punto de vista del desarrollo, es importante centralizar los controles de acceso para evitar inconsistencias en las validaciones.

