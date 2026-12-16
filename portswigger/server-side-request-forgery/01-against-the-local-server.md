# Basic SSRF against the local server

| Información | Detalles |
|---|---|
| Plataforma | PortSwigger |
| Categoría | Server-side request forgery |
| Dificultad | APPRENTICE |
| Estado | Resolved |
| Herramientas | Burpsuite |
| Laboratorio | [Enlace al laboratorio](https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-localhost) |

## 1. Contexto

Un sitio web el cual posee una función para chequear el stock de los productos.

## 2. Objetivo

Cambiar la URL que posee el stock check por ```http://localhost/admin``` para acceder a la interfaz del administrador y borrar al usuario ```carlos```

## 3. Enfoque inicial

La idea es abrir la web en el browser de burpsuite para buscar e interceptar la request que envie la funcionalidad de stock check para probar el modificar la URL.

## 4. Proceso de resolución

![alt text](assets/01/image.png)

El check se encuentra dentro de cada producto, permitiéndote elegir la sucursal donde querés averiguar la disponibilidad del mismo.

![alt text](assets/01/image-1.png)

Acá podemos observar toda la información con respeto a la request qeu envía el botón, podemos ver claramente el path al que apunta, pareciera qeu había que modificar este para que haga en vez de un ```POST``` a este le pegue a la interfaz del admin, para esto aprovechamos que al utilizar el localhost al ser interno la aplicación no suele dudar ni validar si realmente es un admin quien intenta entrar.

![alt text](assets/01/image-2.png)

Como podemos ver alcanzó con cambiar el value del ```stockApi``` por la URL de la interfaz del admin para entrar.

Como el render del burpsuite no puede utilizarse como web normal, al clickear delete no pasaría nada por lo cual para completar el lab desde ahí lo que hacemos es buscar qué haría ese botón a ver si encontramos la ruta para realizar esa eliminación objetivo del laboratorio.

![alt text](assets/01/image-3.png)

Al buscar el nombre nos encuentra en el RAW qué hace ese span que elimina a carlos, por lo cual ahora procedemos a modificar la ```stockApi``` agregandole lo que falta luego del admin/ para proceder con la eliminación.

## 5. Resultado

![alt text](assets/01/image-4.png)

Como podemos observar nos devuelve un 302 found de que efectivmaente se eliminó o movió a carlos (depnde si tiene un delete real o lógico)

AL recargar la página del browser nos da el lab como completo.

![alt text](assets/01/image-5.png)

## 6. Aprendizajes

- Encontrar el punto interno de movimiento entre las rutas de la API.
- Aprovechar la falta de validación y acceso.
- Inspeccionar el HTML en busca de información para lograr el objetivo.
