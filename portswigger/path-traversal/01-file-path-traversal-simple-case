# File path traversal, simple case

| Información | Detalles |
|---|---|
| Plataforma | PortSwigger |
| Categoría | Path traversal |
| Dificultad | Apprentice |
| Estado | Resuelto |
| Herramientas | Burp Suite |
| Laboratorio | [Enlace al laboratorio](https://portswigger.net/web-security/file-path-traversal/lab-simple) |

## 1. Contexto

Una web vulnerable a path traversal a través de cómo nos despliega las imágenes.

## 2. Objetivo

Se me solicita recuperar el contenido del archivo passwd dentro del directorio /etc/.

```
/etc/passwd
```

## 3. Enfoque inicial

La letra ya te da el camino por dónde seguir, ya que nos dice que la vulnerabilidad se encuentra específicamente a través de como la web trae las imágenes, por lo cual la idea será interceptar con burp el get de esa imágen para editar el directorio del cual la extrae para que de esa forma en vez de desplegar la imagen despliegue el contenido del archivo.

Para esto lo que se necesita saber es el movimiento dentro de los directorios el clásico ```..``` para movernos hacia atrás, con esto lo que busco es que se salga del directorio donde espera encontrar una coincidencia con una imagen en específico para ir hasta el directorio objetivo.

## 4. Proceso de resolución

![alt text](assets/01/image.png)

Se puede observar en el burpsuite la request http, el GET que trae la imagen.

Bajo la premisa de que no importa cuantos ```/../../``` ponga antes no se va a romper la request ni tirará error, para evitar tener que ir probando de a un movimiento para atras por request enviada hasta dar con archivo que queremos, me aprovecho de esto y exagero con los "pasos hacía atras" para no fallar.

```/../../../../../../../../etc/passwd```

Detalles prácticos, envio la request que observamos en el paso anterior al repeater para poder probar todas las veces necesarias y desde ahí le cambio el value.

## 5. Resultado

![alt text](assets/01/image-1.png)

Como podemos obsevar al no tener control de cómo arma la ruta efectivamente nos salimos del directorio y desplegamos lo que efetivamente queríamos.

![alt text](assets/01/image-2.png)

## 6. Aprendizajes

- Comprendí cómo funciona la navegación relativa entre directorios.
- Identifiqué el riesgo de utilizar datos proporcionados por el usuario para acceder al sistema de archivos.
- Comprendí la importancia de validar y restringir las rutas de acceso en el servidor.
