# SSRF with blacklist-based input filter

| Información | Detalles |
|---|---|
| Plataforma | PortSwigger |
| Categoría | Server-side request forgery |
| Dificultad | PRACTITIONER |
| Estado | Resolved |
| Herramientas | Burpsuite |
| Laboratorio | [Enlace al laboratorio](https://portswigger.net/web-security/ssrf/lab-ssrf-with-blacklist-filter) |

## 1. Contexto

Un sitio web con una función en los productos 'stock check' a través de la cual se puede lograr ingresar al panel de administrador.

## 2. Objetivo

Utilizar la función de Stock Check para ingresar al `http://localhost/admin` y eliminar el usuario carlos eludiendo dos defensas débiles implementadas por el desarrollador.

## 3. Enfoque inicial

Utilizar la función como está prevista para ver qué tiene la request y la response para intentar reconocer las defensas y como segundo paso cambiar el stockApi a ```stockApi=http://localhost/admin``` con el mismo fin de detectar las defensas para analizar opciones para sortearlas.

## 4. Proceso de resolución

![alt text](assets/03/image.png)

Como vemos en esta oportunidad al intentar pegarle al localhost/admin nos devuelve un mensaje de que la request fue rechazada por seguridad, la búsqueda ahora va por dónde está haciendo las comprobaciones y principalmente de qué manera para poder corregirlo.

Ante no encontrar mucho decidí buscar específicamente la pista del título\

![alt text](assets/03/image-1.png)

A partir de esto el siguiente paso es probar utilizar algo distinto que la palabra ```localhost```, probemos modificar las mayusculas y minúsculas

```http://LoCaLhOSt/AdMIn```

![alt text](assets/03/image-2.png)

Esto ya bastó para obtener un 200 y entrar al panel de administrador, así que ahora la idea es enviar la URL para enviar a ```carlos``` pero modificando las palabras con las mismas mayúsculas y minúsculas.

![alt text](assets/03/image-3.png)

Ni siquiera hizo falta modificar más letras, como una prueba extra voy a intentar pasar `/admin` escrito normal.

![alt text](assets/03/image-5.png)

Esto lo hago específicamente para corroborar que la doble verificacion no es otra cosa que el tener en la blacklist ambas palabras tanto `localhost` como `admin` , con solo variar una mayúscula en cualquiera de ellas es más que suficiente para sortear la seguridad.

## 5. Resultado

![alt text](assets/03/image-4.png)

Como vemos el lab queda resuelto.

## 6. Aprendizajes

- Concepto de blacklist, el cual es muy ineficiente ya que tengo que agregar todas las combinaciones posibles dado que necesito que la entrada coincida 1a1 con cada caracter que tenga ingresado.
