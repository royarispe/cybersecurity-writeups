# Blind OS command injection with time delays

| Información | Detalles |
|---|---|
| Plataforma | PortSwigger |
| Categoría | OS command injection |
| Dificultad | PRACTITIONER |
| Estado | Solved |
| Herramientas | Burpsuite |
| Laboratorio | [Enlace al laboratorio](https://portswigger.net/web-security/os-command-injection/lab-blind-time-delays) |

## 1. Contexto

Webapp que contiene una vulnerabilidad del tipo `Blind OS command injection` a través de `Feedback function`

## 2. Objetivo

Conseguir una ejecución con deleay cercano a los 10 segundos

## 3. Enfoque inicial

Para esto el comando más común que podemos usar es el [ping](https://www.geeksforgeeks.org/linux-unix/ping-command-in-linux-with-examples/) dentro de este tenemos muchos parámetros que podemos utilizar, como intervalos, esperas , etc. En este caso al idea es pedir varios a una dirección para que la ejecución del comando demore algo cercano a los segundos solicitados.

## 4. Proceso de resolución

Como siempre, revisemos la página web, busquemos la funcion de feedback, ejecutémosla e interceptemos la request que envía para poder ahí (en el repeater) modificar los valores.

![alt text](assets/02/image.png)

![alt text](assets/02/image-1.png)

![alt text](assets/02/image-2.png)

Para tirar el comando ping en este caso enviamos el operador OR el cual es `||` para al momento en el que no envia bien el email ejecuta nuestro ping

![alt text](assets/02/image-3.png)

## 5. Resultado

![alt text](assets/02/image-4.png)

![alt text](assets/02/image-5.png)

Como podemos observar, la estrategía de pedir 10 ping al local host nos da una demora de cerca de los 10 segundos solicitados por lo cual el laboratorio queda completo.

## 6. Aprendizajes

- Comprendí que el operador OR (`||`) de la shell ejecuta el segundo comando cuando el anterior finaliza con un código de salida distinto de cero.
- Aprendí que, en una Blind OS Command Injection, el tiempo de respuesta puede servir como evidencia indirecta de la ejecución de comandos.
- Comprendí que el comando `ping` puede generar una demora debido al intervalo entre los paquetes enviados, aunque su parámetro `-c` indique cantidad y no tiempo.
- Utilicé la dirección `127.0.0.1` (localhost) ya que hace referencia al propio equipo donde se ejecuta el comando, sin depender de un servidor externo.

## 7. Referencias

- [PING](https://www.geeksforgeeks.org/linux-unix/ping-command-in-linux-with-examples/)
