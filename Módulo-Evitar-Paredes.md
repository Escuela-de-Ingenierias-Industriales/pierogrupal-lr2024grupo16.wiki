# 1. Descripción
Para este módulo será clave el diseño de varios subsistemas que manejarán el comportamiento del PIERO. Entre ellos, el módulo de sensores, motores y leds. Además de los encargados del control de señalización y de control de potencia de motores.

![image](https://github.com/user-attachments/assets/6fcd712e-510f-415e-a245-907b5975c389)

## 1.1. Subsistema de Sensores

Se trata de dos señales analógicas que nos proporciona la placa arduino. Estas señales analógicas proporcionarán un valor entre 0 y 1024 dependiendo a la distancia a la que haya un obstáculo. debido a que el rango máximo de medición corresponde a 3 metros, se integrará una ganancia que nos calcule el valor de la distancia medida.
 
![image](https://github.com/user-attachments/assets/152eb6e5-b693-4fda-aef0-b5660d4661e7)

Este método de calibración puede tener unos errores que pueden afectar a la correcta medición. Para ello, se ha hecho una calibración manual con el uso de un metro y posicionando los sensores a diversas distancias para ver que valores nos proporciona. Dichos datos los traspasamos a un archivo Excel para poder obtener una mejor aproximación según la recta de tendencia de dichos valores.

![image](https://github.com/user-attachments/assets/d06eb6ee-4d63-4048-9c5c-c265a61a56d5)

## 1.2. Subsistema de Motores

Este modulo se encargará de repartir la potencia a los motores izquierdo y derecho según un vector de entrada [+-255,+-255]. 

![image](https://github.com/user-attachments/assets/6e288dd4-d440-4a77-8516-eba0c9b4d31e)

## 1.3. Subsistema de Leds

Para seleccionar el color del led, es decir, las componentes RGB, se hará uso de un número binario de 4 bits, esto se debe a que cada bit del número representará un color, en este caso las combinaciones son las siguientes:
*"0001" -> Verde
*"0010" -> Rojo
*"0100" -> Azul
Para el caso del bit mas significante, cuando este esté a "1" lógico, activará la intermitencia de dicho color, es decir:</p>
*"1001" -> Verde Parpadeante
*"1010" -> Rojo Parpadeante
*"1100" -> Azul Parpadeante
Con estas combinaciones se podrá señalizar correctamente el sensado de obstáculos.

![image](https://github.com/user-attachments/assets/2396b554-cb95-4159-9028-3eefb16a18ab)
## 1.4. Subsistema de control de Leds

Para la señalización de obstáculos cercanos se pide que, cuando un sensor detecte un objeto se encienda un color especifico en el led, las especificaciones son las siguientes, si el robot no detecta ningún obstáculo, se encenderá en led verde; si se detecta un obstáculo a la izquierda o derecha, se encenderán los leds rojo o azul, respectivamente; si ambos sensores detectan un obstáculo, se encenderá el led rojo con intermitencia.
Para la realización, se ha supuesto que hay obstáculo cuando la distancia medida por el sensor es menor que 20 cm. A través de lógica con puertas AND y comparadores se irán asignando los valores del número de 4 bits.
![image](https://github.com/user-attachments/assets/46220746-85fd-434c-abde-007b612a10f1)

##1.5. Subsistema de controlador

Este subsistema será el encargado de transmitir la señal PWM desde los sensores hasta los motores, su funcionamiento es muy básico. El sensor izquierdo se encargará de manejar la rueda derecha, aumentando o disminuyendo su velocidad de manera proporcional a la distancia medida, lo mismo ocurre con el sensor derecho y la rueda izquierda. Al manejar cada sensor la rueda contraria, cuando disminuye su distancia, hará que la rueda disminuya su velocidad por lo que permitirá realizar el giro para evitar el obstáculo.
![image](https://github.com/user-attachments/assets/a1192b17-1a7a-4ce3-bc34-ae4067d7a98b)
##1.6. Resultados

En el primer video se observará el funcionamiento del módulo, como se puede comprobar, el Piero evita los obstáculos menos en ciertas ocasiones en las que el obstáculo es de tamaño reducido, como puede ser las patas de una silla, ya que son complicados de detectar. Otro problema que se puede observar es, que dependiendo del ángulo con el que el Piero se aproxime a un obstáculo puede llegar a pararse, debido a que ambos sensores están detectando un objeto próximo y la señal enviada a los motores es muy reducida, por lo que el Piero permanecerá estático. Una forma de solucionar este problema sería mandar una consigna negativa a los motores cuando haya un obstáculo cerca para poder moverse en reversa.

https://github.com/user-attachments/assets/af628ead-2400-49a0-8a27-24799de93888

En cuanto al segundo vídeo, se comprueba que el módulo de señalización funciona correctamente, en este modelo se ha tenido que sustituir el color azul por el amarillo.

https://github.com/user-attachments/assets/1f201c0b-5263-4c6b-ba0f-cae794c35a65
