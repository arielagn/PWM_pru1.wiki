Welcome to the PWM_pru1 wiki!

# Conexionado electrónico a la placa ESP32
## Propósito: 
El propósito de estos esquemas es la de mostrar el conexionado de un sensor de distancia, pulsadores, lámparas led, con el fin de tener disponible estos dispositivos para su uso en los programas de comunicaciones IOT.
Los dispositivos, cantidades y puertos usados son solo de guía y a modo de ejemplo para poder utilizar el programa provisto para la clase. 

![pwm1](https://github.com/arielagn/PWM_pru1/blob/main/wiki_images/pwm1.png)

Alimentación: La placa ESP32 se alimenta desde el cable USB con 5V. Estos 5V también se encuentra en el pin VIN. La placa posee un regulador que baja esta tensión a 3,3V. Esta tensión se usa para las entradas y salida digitales. 
La placa de prototipo cuenta con dos líneas verticales marcadas con color rojo y azul. Los cables marrón y negro se utilizaron para conectar estas líneas con el ESP32 para contar con 3,3V en el rojo y GND en el azul. 

## Conexión de LEDS:

Los leds están conectados a los pines D25, D26 y D27. La pata larga del led es el Ánodo y va hacia la tensión positiva (en este cado la placa ESP32), la pata corta va hacia las resistencias. El otro terminal de las resistencias va todas a la línea azul de GND. De esta manera, cuando la salida digital del ESP32 esta en nivel alto, los pines tendrán 3,3V con respecto a GND y el led se encenderá. 
En mi cado use unas resistencias de 1Kohm, pero pueden usar las provistas por el kit cambiando un poco la luminosidad de estos.

![pwm2](https://github.com/arielagn/PWM_pru1/blob/main/wiki_images/pwm2.png)

Los pulsadores tienen un lado largo y uno corto. Los pines sobre el lado largo están en cortocircuito, por este motivo, usaremos solo dos terminales sobre el lado corto. Un terminal se conecta a la línea de 3,3V. El otro se conecta a una resistencia (del kit) y de esta resistencia a la línea de GND. Sobre la conexión entre el pulsador y la resistencia se conecta a los pines D34 y D35. 

## Conexionado sensor de distancia:

El sensor de distancia tiene cuatro conexiones: VCC, TRIG, ECHO y GND. La alimentación debe ser de 5V, por lo que son conectados todos los cables sobre el lado izquierdo del ESP32, donde se dispone del pin VIN. 
TRIG debe ser conectada a un pin que actúe como salida digital, en este caso D12.
ECHO debe ser conectado a un pin que actúe como entrada digital, en este caso D13.

![pwm3](https://github.com/arielagn/PWM_pru1/blob/main/wiki_images/pwm3.png)

# Node Red

Para la parte de node red vamos a importar el flow siguiente:

[Codigo Node-Red](https://github.com/arielagn/PWM_pru1/blob/main/flow_node_red.txt)

Nos queda: 
![node1](https://github.com/arielagn/PWM_pru1/blob/main/wiki_images/node1.png)

Y la interface visual Web:

![node2](https://github.com/arielagn/PWM_pru1/blob/main/wiki_images/node2.png)

