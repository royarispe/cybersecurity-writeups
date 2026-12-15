# Exploiting a mass assignment vulnerability

| Información | Detalles |
|---|---|
| Plataforma | PortSwigger |
| Categoría | API testing |
| Dificultad | PRACTITIONER |
| Estado | Solved |
| Herramientas | Burpsuite |
| Laboratorio | [Enlace al laboratorio](https://portswigger.net/web-security/api-testing/lab-exploiting-mass-assignment-vulnerability) |

## 1. Contexto

Una aplicación vulnerable a [Mass assignment](https://cheatsheetseries.owasp.org/cheatsheets/Mass_Assignment_Cheat_Sheet.html) que debemos explotar.

## 2. Objetivo

Comprar la chaqueta de cuero sin dinero.

## 3. Enfoque inicial

Como nos dice que tenemos que comprar la chaqueta el enfoque será de hacer el proceso de compra hasta obtener un esperado "sin fondos" para interceptar las request asociadas y ver dónde podemos meter mano.

## 4. Proceso de resolución

![alt text](assets/03/image.png)

Efectivamente vemos que al intentar comprar se nos rechaza por fondos insuficientes.

![alt text](assets/03/image-1.png)

Dentro de burpsuite las request que llaman la atención son sin dudas las que tienen de URL `/api/checkout`

![alt text](assets/03/image-2.png)

### POST

![alt text](assets/03/image-3.png)

### GET

![alt text](assets/03/image-4.png)

Lo interesante de esto es que al cruzarlas vemos qué se envía en el POST que intenta comprar y qué otros parámetros están ocultos pero se muestran en el GET.

Resulta interesante intentar enviar un POST en el repeater agregando en el body el atributo `chosen_discount` con un valor de `100` para intentar comprarlo sin fondos.

![alt text](assets/03/image-5.png)

![alt text](assets/03/image-6.png)

Vamos a actualizar la página:

## 5. Resultado

![alt text](assets/03/image-7.png)

Con esto el descuento queda aplicado y el LAB queda resuelto.

## 6. Aprendizajes

- Comprendí en qué consiste una vulnerabilidad de Mass Assignment y el riesgo de aceptar propiedades que el usuario no debería poder modificar.
- Desde el punto de vista del desarrollo, es importante definir explícitamente qué campos de un objeto puede modificar el cliente.
- Los valores que forman parte de la lógica de negocio, como los precios y descuentos, deben ser controlados y validados desde el backend.
- Un código de respuesta HTTP exitoso no necesariamente implica que se haya efectuado correctamente la operación solicitada.

## 7. Referencias

- [Mass assignment](https://cheatsheetseries.owasp.org/cheatsheets/Mass_Assignment_Cheat_Sheet.html)

