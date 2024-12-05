# 1. Descripción
En este módulo denominado "Baldosas4100cm" se tratará de medir, haciendo uso de los encoders, la distancia que el robot va recorriendo en un movimiento rectilíneo, el objetivo será que el robot recorra un total de 10 baldosas de la escuela, lo que equivale a 4100 centímetros, una vez dichas baldosas sean recorridas, el robot deberá parar.
La programación realizada se representa en la siguiente imagen:

![image](https://github.com/user-attachments/assets/9a4694dd-fce8-48cd-86a8-54323fd825ad)

Se hará uso de dos subsistemas esenciales, el subsistema referente a los codificadores como ya se ha dicho y el subsistema de motores ya comentado en el módulo de evitar paredes.
 ## 1.1 Subsistema Encoder Distancia.

![image](https://github.com/user-attachments/assets/17db569a-057b-44f5-9f54-1c272640712b)

Este módulo en Simulink tiene como objetivo medir el desplazamiento de un robot móvil utilizando dos encoders conectados a un Arduino. A través de la captura de señales provenientes de las ruedas del robot, el sistema es capaz de calcular tanto el número de revoluciones acumuladas como el desplazamiento total en metros, proporcionando información clave para el monitoreo y control del movimiento.

El sistema comienza recibiendo las señales de los encoders, las cuales son gestionadas mediante bloques Arduino configurados para capturar los impulsos de rotación de cada rueda a través de pines específicos. Estas señales representan el número de pasos o pulsos generados por las ruedas al desplazarse. 

El valor de las revoluciones pasa a una ganancia, donde se aplica un factor de conversión para transformar las revoluciones en distancia recorrida en metros. Este factor toma en cuenta el diámetro de las ruedas, expresado en metros, así como el número de pulsos que genera cada rueda por cada revolución completa. De este modo, el sistema traduce las rotaciones de las ruedas en términos de desplazamiento lineal, permitiendo conocer cuánto ha avanzado el robot.