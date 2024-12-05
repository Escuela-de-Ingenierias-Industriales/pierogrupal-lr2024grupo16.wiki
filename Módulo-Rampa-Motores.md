# 1. Descripción
![image](https://github.com/user-attachments/assets/d1c80a5d-cf52-4566-99cd-cb188e37e654)
Este sistema se encargará de leer varios parámetros necesarios para realizar posteriormente el control por bucle abierto. A través del bloque "Scenario", se le envía una señal en forma de rampa a un subsistema denominado Piero_HW, en este subsistema tenemos a la entrada el subsistema de motores, que se encargará de leer los datos de la rampa, y, por tanto, aplicar dichas velocidades a los motores, acelerando y decelerando en todo el rango de valores según la rampa:

![image](https://github.com/user-attachments/assets/1d79f459-b7fe-4dc3-815f-c826ba995f93)

Posteriormente, a la salida del bloque piero_HW, se tiene un subsistema de encoders velocidad, que proporcionará a la salida la velocidad detectada en los motores. Estos parámetros de velocidad leídos por el encoder se almacenarán un diversas variables que nos ayudarán a realizar un estudio posterior.