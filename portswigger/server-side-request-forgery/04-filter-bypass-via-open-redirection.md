# SSRF with filter bypass via open redirection vulnerability

| Información | Detalles |
|---|---|
| Plataforma | PortSwigger |
| Categoría | Server-side request forgery |
| Dificultad | PRACTITIONER |
| Estado | Resolved |
| Herramientas | Burpsuite |
| Laboratorio | [Enlace al laboratorio](https://portswigger.net/web-security/ssrf/lab-ssrf-filter-bypass-via-open-redirection) |

## 1. Contexto

Aplicación con una funcionalidad de `stock check` la cual trae información del sistema interno.

## 2. Objetivo

Entrar a la interface de admin y elimianr al usuario `carlos`.

## 3. Enfoque inicial

Entrar a la web y utilizar la función mencionada para interceptarla con burpsuite, enviarla al repeater y poder modificarla para acceder al panel admin.

## 4. Proceso de resolución

![alt text](assets/04/image.png)

Una vez ubicado vemos en el value hacía donde navega para traer la información.

![alt text](assets/04/image-1.png)

Pruebo un `/admin` básico para probar.

![alt text](assets/04/image-2.png)

En respuesta a la siguiente prueba de mandarle ahí la dirección y puerto abierto del admin vemos que nos da error al intentar enviar una URL distinta.

Al no tener más pistas de por donde ir, buscamos en el browser y vemos una funcionalidad que antes no estaba `next product`, la idea es utilizar el botón y ver que intercepta burpsuite.

![alt text](assets/04/image-3.png)

![alt text](assets/04/image-4.png)

Acá podemos ver como una nos devuelve la página, pero la que es interesante es la anterior, ya que para avanzar al siguiente producto parte desde el que está y recibe como un atributo el siguiente al que navega, la idea es utilizar este para que en vez de que nos navegue al siguiente producto nos rediriga al panel del administrador.

![alt text](assets/04/image-5.png)

Efectivamente, la URL que se envía como valor a ese atributo no está controlada.

Pero como vemos esta no nos despliega lo que queremos ver en pantalla, por lo cual la idea será utilizar esta lógica de navegación en el `stock check` para que nos cargue el panel del admin.

![alt text](assets/04/image-6.png)

Ahora si efectivamente nos dejó pasar el path del panel del administrador por ese atributo, ahora para eliminar al usuario buscamos dentro de la web, cuál es la ruta para hacerlo.

![alt text](assets/04/image-7.png)

## 5. Resultado

![alt text](assets/04/image-8.png)

Modificamos el `path` de la request y la enviamos para efectuar la eliminación.

![alt text](assets/04/image-9.png)

## 6. Aprendizajes

- Comprendí cómo una vulnerabilidad de Open Redirection puede aumentar el impacto de una vulnerabilidad SSRF.
- No alcanza con validar únicamente la URL inicial de una request, sino que también se deben controlar las redirecciones que realiza el servidor.
- Aprendí que dos funcionalidades que por separado parecen inofensivas pueden, al combinarse, generar un problema de seguridad.
- Desde el punto de vista del desarrollo, es importante controlar a qué recursos internos tiene permitido acceder una aplicación.
