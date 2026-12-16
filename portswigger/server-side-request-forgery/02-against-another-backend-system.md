# Basic SSRF against another back-end system

| Información | Detalles |
|---|---|
| Plataforma | PortSwigger |
| Categoría | Server-side request forgery |
| Dificultad | APPRENTICE |
| Estado | Resolved |
| Herramientas | Burpsuite |
| Laboratorio | [Enlace al laboratorio](https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-backend-system) |

## 1. Contexto

Utilizar la función de stock check con al que cuenta la web para scanear el rango de IP ```192.168.0.x``` interno para encontrar la interface del amdin en el ```puerto 8080```

## 2. Objetivo

Eliminar al usuario ```carlos``` ingresando como admin a través de la interface expuesta.

## 3. Enfoque inicial

Explorar la web, ver qué dispara por detras el stock checker para ver las opciones disponibles para explorar el rango de IP.

## 4. Proceso de resolución

![alt text](assets/02/image.png)

Al utilizar el botón encontramos la request que hay detrás, miro la stockApi seleccionando el resultado para verlo en el Inspector con el Decodedform.

![alt text](assets/02/image-1.png)

Como vemos le pega al puerto 8080 con la primera IP del rango mencionado 192.168.0.1, la primera prueba será enviar la request al repeater y ver que pasa si en esa misma IP le pego a ```/admin``` en vez de a products.

![alt text](assets/02/image-2.png)

Como vemos no funciona por lo cual la interfaz del admin no se encuentra en esa primera IP.

Como siguiente paso, dado que tengo que probar todo el rango de la IP para ver dónde está la interfaz abierta, envio la request original al ```Intruder``` para generar un ataque que vaya pegandole con el stockApi anterior pero que vaya incrementando en 1 el valor del 4to octeto para explorar de la 2 (la que le sigue a esta que ya probamos hasta la 254) ya que la 255 está reservada para el broadcast.

![alt text](assets/02/image-3.png)

![alt text](assets/02/image-4.png)

Corro el ataque y ordeno por el ```Status code``` para ver cual efectivamente entra.

![alt text](assets/02/image-5.png)

Luego de unos minutos de estar corriendo efectivamente confirmo la hipotesis, obtengo un 200, y al entrar a ver la response vemos que existe el ```<span>``` para eliminar usuarios, por lo cual efectivamente ingresamos al panel del admin.

Extraemos de ahí cual es la request para cumplir el lab eliminando a ```carlos```.

![alt text](assets/02/image-6.png)

Ahí vemos la URL entera a la cual debemos pegarle, aunque también podríamos reconstruirla desde el payload que nos dio el 200, el cual lleva el valor de ```157```.

Ahora volvemos al Repeater y enviamos en la request la URL para elimiar a carlos.

![alt text](assets/02/image-7.png)

## 5. Resultado

![alt text](assets/02/image-8.png)

Al actualizar el browser vemos como efectivamente el lab quedó resuelto, el usuario carlos fue efectivamente eliminado.

## 6. Aprendizajes

- Utilización del Intruder, específicamente la opción de `numbers`.

