# Multi-step process with no access control on one step

| Información | Detalles |
|---|---|
| Plataforma | PortSwigger |
| Categoría | Access control |
| Dificultad | PRACTITIONER |
| Estado | Solved |
| Herramientas | Burpsuite |
| Laboratorio | [Enlace al laboratorio](https://portswigger.net/web-security/access-control/lab-multi-step-process-with-no-access-control-on-one-step) |

## 1. Contexto

Aplicación con múltiples pasos para dar rol de admin a un usuario pero débiles.

## 2. Objetivo

Explotar lo débil de los pasos para cambiar el rol de un usuario y hacer admin a el nuestro `wiener:peter`.

## 3. Enfoque inicial

Entrar con las credenciales de adminsitrador disponibles `administrator:admin`, modificar el rol de un usuario a admin y ver qué es lo que ocurre detrás para lograr upgradear al nuestro.

## 4. Proceso de resolución

Entramos al panel de administrador, le damos a hacer admin a `carlos` y el primer cambio es un paso extra de confirmación:

![alt text](assets/03/image.png)

Lo que ocurre por detrás es: 

![alt text](assets/03/image-1.png)

Ahora observemos qué tiene de diferente con el que efectivamente hace el cambio en el rol al darle `yes`

![alt text](assets/03/image-2.png)

Como vemos el único cambio que tiene es que agrega un `confirmed=true` al action del upgrade, al igual que en un caso anterior, vamos a loguear con nuestro usuario y tomar la cookie de la sesión, para cambiar en el repeater dicha cookie y el user para promoverlo a admin.

![alt text](assets/03/image-3.png)

![alt text](assets/03/image-4.png)

Con esos dos cambios alcanzó para darnos rol admin, dado que no tenía más seguridad que esa confirmación.

## 5. Resultado

![alt text](assets/03/image-5.png)

Como vemos al actualizar obtenemos el panel de amdinistrador, lo que re confirma la resolución del laboratorio.

## 6. Aprendizajes

- No alcanza con validar los permisos del usuario al inicio de un proceso, sino que se deben validar en cada uno de sus pasos.
- No se puede asumir desde el backend que el usuario seguirá necesariamente el flujo planteado desde el frontend.
- Desde el punto de vista del desarrollo, cada request debe contar con sus propios controles de autorización, independientemente de las validaciones realizadas anteriormente.
