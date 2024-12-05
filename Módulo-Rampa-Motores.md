# 1. Descripción
![image](https://github.com/user-attachments/assets/d1c80a5d-cf52-4566-99cd-cb188e37e654)
Este sistema se encargará de leer varios parámetros necesarios para realizar posteriormente el control por bucle abierto. A través del bloque "Scenario", se le envía una señal en forma de rampa a un subsistema denominado Piero_HW, en este subsistema tenemos a la entrada el subsistema de motores, que se encargará de leer los datos de la rampa, y, por tanto, aplicar dichas velocidades a los motores, acelerando y decelerando en todo el rango de valores según la rampa:

![image](https://github.com/user-attachments/assets/1d79f459-b7fe-4dc3-815f-c826ba995f93)

A la salida del bloque piero_HW, se tiene un subsistema de encoders velocidad, que proporcionará a la salida la velocidad detectada en los motores. Estos parámetros de velocidad leídos por el encoder se almacenarán diversas variables que servirán para realizar un estudio posterior.
 # 1.1. Subsistema Piero Hardware

![image](https://github.com/user-attachments/assets/49378a26-cc38-419c-83cd-6547a6b69ab4)

Como se ha comentado antes, será el encargado de aplicar los valores de la rampa a los motores y leer la respuesta con los encoders.

#1.2. Subsistema Encoder Velocidad
![image](https://github.com/user-attachments/assets/7bb2be10-4ce2-49e9-8376-f6b3edefd63c)
Se trata de el mismo bloque de 
