# Finding and exploiting an unused API endpoint

| Información | Detalles |
|---|---|
| Plataforma | PortSwigger |
| Categoría | API testing |
| Dificultad | PRACTITIONER |
| Estado | Solved |
| Herramientas | Burpsuite |
| Laboratorio | [Enlace al laboratorio](https://portswigger.net/web-security/api-testing/lab-exploiting-unused-api-endpoint) |

## 1. Contexto

Aplicación web con un endpoint oculto que se puede explotar.

## 2. Objetivo

Comprar una chaqueta de cuerpo por 0 dólares.

## 3. Enfoque inicial

Loguear con las credenciales e ir al producto mencionado y probar las funcionalidades interceptando las request en burpsuite para encontrar cuál y de que manera modificarlas.

## 4. Proceso de resolución

![alt text](assets/02/image.png)

![alt text](assets/02/image-1.png)

Al entrar al producto vemos entre lo interceptado un endpoint llama la atención ya que trae el precio del producto y el objetivo del lab viene por ahí.

![alt text](assets/02/image-2.png)

![alt text](assets/02/image-3.png)

Lo envío al Repeater y la idea ahora es modificar el método, el path y el body para intentar modificar el precio.

Probamos cambiar el get por un PATCH , al producto 1 el cual es la chaqueta objetivo.

![alt text](assets/02/image-5.png)

![alt text](assets/02/image-6.png)

Como vemos la idea está bien pero hay error en el `Content-Type` que olvidé modificar.

![alt text](assets/02/image-7.png)

![alt text](assets/02/image-8.png)

Al agregarle ahora si en el body un JSON que cambia el valor del price efectivamente obtenemos una respuesta positiva, `{"price":0}`

![alt text](assets/02/image-9.png)

![alt text](assets/02/image-10.png)

## 5. Resultado

![alt text](assets/02/image-11.png)

Tras agregarlo a carrito procedemos con la compra sin dinero y vemos cómo efectivamente se nos permite y resolvemos el laboratorio.

## 6. Aprendizajes

- No todas las funcionalidades de una API están necesariamente disponibles desde la interfaz de la web.
- Comprendí mejor la importancia del `Content-Type`, ya que de este depende cómo se interpreta el contenido que enviamos en el body de la request.
- Desde el punto de vista del desarrollo, no alcanza con limitar lo que el usuario puede hacer desde el frontend, sino que es necesario controlar desde el backend qué operaciones tiene permitido realizar.

