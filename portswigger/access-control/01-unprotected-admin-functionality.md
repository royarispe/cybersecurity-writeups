# Unprotected admin functionality with unpredictable URL

| Información | Detalles |
|---|---|
| Plataforma | PortSwigger |
| Categoría | Access control |
| Dificultad | APPRENTICE |
| Estado | Solved |
| Herramientas | Browser |
| Laboratorio | [Enlace al laboratorio](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality-with-unpredictable-url) |

## 1. Contexto

Una aplicación web con un panel de administrador inseguro, la dificultad es que tiene una ubicación dificil de acceder pero que se muestra en algún lugar.

## 2. Objetivo

Entrar al panel de administrador y eliminar al usuario `carlos`.

## 3. Enfoque inicial

Levantar el lab e inspeccionar el sitio en busca de dónde se muestra la ruta al panel de administración.

## 4. Proceso de resolución

![alt text](assets/01/image.png)

![alt text](assets/01/image-1.png)

Como podemos ver dentro del código dejaron la validación del admin expuesta.

La idea a continuación es pegarle directamente a la ruta del panel para ver si la validación solo se encuentra en ese if.

![alt text](assets/01/image-2.png)

Efectivamente permitió acceder sin mayores problemas.

## 5. Resultado

![alt text](assets/01/image-3.png)

Tras darle a `Delete` al usuario quedó eliminado y el laboratorio completo.

## 6. Aprendizajes

- La seguridad no puede depender de simplemente 'ocultar' las cosas.
- Que una funcionalidad no esté visible desde la interfaz no significa que el usuario no pueda acceder a ella.
- Es necesario validar desde el backend que el usuario tenga los permisos correspondientes para acceder a una funcionalidad administrativa.
