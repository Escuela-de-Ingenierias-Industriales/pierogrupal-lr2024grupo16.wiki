# Estudio de las partes del robot PIERO: Dispositivos y Cableado

## 1. Partes Generales

Se describirán, inicialmente, las distintas partes generales que componen un robot PIERO. La selección de componentes o el diseño del robot dependerá del usuario. La gran parte de estas plataformas móviles contendrán las siguientes partes: 
* **Estructura.** Chasis del robot en el que se encuentran montados todos los componentes.
* **Software.** Programación y algoritmos encargados de las decisiones de control.
* **Sensores.** Necesarios para observar el entorno y obtener información necesaria para su uso.
* **Motores.** Actuadores del robot, encargados de realizar el movimiento de la plataforma.
* **Microcontrolador.** Será el cerebro de nuestro PIERO, recibirá las distintas señales procedentes de los sensores, y conforme a esas señales y a la programación realizada, controlará los actuadores.
* **Batería.** Necesitamos una fuente de alimentación que alimente todos los componentes de la plataforma móvil.
* **Controlador de Potencia.** Encargado de administrar las diversas potencias necesarias para el control de los motores. 
* **Ruedas.** Accionadas por los motores, normalmente, a parte de las ruedas actuadoras, se añade una rueda libre que ayuda a la estabilización de la plataforma.
* **Conexiones.** Cableado entre los distintos componentes físicos descritos.
* **Displays, LEDs e Interruptores.** Necesarios para controlar el estado del PIERO, como nivel de batería, encendido o apagado, etc.

El PIERO con el que se trabajará en la asignatura de Laboratorio de Robótica, en este caso, el correspondiente al grupo 16, está compuesto de las partes descritas anteriormente, se detallará, a continuación, en los componentes usados y en el diseño.

## 2. Descripción Detallada
### 2.1. Estructura
El robot cedido por el laboratorio está construido a base de una estructura circular de plástico muy resistente, diseñada específicamente para el montaje de los componentes. En cuanto al montaje casero, para abaratar costes, se hará uso de un recipiente de plástico que podamos encontrar en cualquier tienda.

<p align="center">
  <img src="https://github.com/user-attachments/assets/9c04feed-adab-4736-8c3b-6340ab8a0e3a" />
</p>

<p align="center">
  Ilustración 1: Robot PIERO cedido G16
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/87e18bb0-4ac9-418a-92e4-11e069f43872" />
</p>

<p align="center">
  Ilustración 2: Robot PIERO Casero
</p>

### 2.2. Software

La programación del robot se realizará a través del Software MATLAB, se hará uso de la herramienta Simulink proporcionada. Como principal objetivo del código a cumplir será la evasión de obstáculos autónoma, es decir, a través de la información recibida por los sensores, el programa tendrá que hacer un control sobre las velocidades lineales y angulares de cada motor para evitar dichos obstáculos posibles en su camino.

### 2.3. Sensores

Principalmente se compone de un par de sensores de distancia de ultrasonidos US-016 que se encargarán de medir las distancias de los posibles obstáculos.

<p align="center">
  <img src="https://github.com/user-attachments/assets/fe1b1202-9a3a-4edf-a581-3b00436f86fd" />
</p>

<p align="center">
  Ilustración 3: Sensor Ultrasonidos US-016
</p>

Además de ultrasonidos, se podrá implementar el uso de sensores láser VL53L0X para una medición de la distancia más completa.

<p align="center">
  <img src="https://github.com/user-attachments/assets/c1d5eb6b-994e-4b6d-ab57-9e8a8a5b930a" />
</p>

<p align="center">
  Ilustración 4: Sensor Láser VL53L0X
</p>

[Sensor  Ultrasonidos US-016. Enlace de Compra](https://es.aliexpress.com/item/32909410388.html?spm=a2g0o.productlist.main.1.321e6c91xj00cf&algo_pvid=901d6920-2c9e-43d4-9ffb-722f49b5059e&algo_exp_id=901d6920-2c9e-43d4-9ffb-722f49b5059e-0&pdp_npi=4%40dis%21EUR%211.49%211.34%21%21%211.62%211.46%21%40211b664d17270243457883772efb68%2112000023214576794%21sea%21ES%210%21ABX&curPageLogUid=LJyqZYvXpDcX&utparam-url=scene%3Asearch%7Cquery_from%3A)

[Sensor Láser VL53L0X. Enlace de Compra](https://es.aliexpress.com/item/1005005127057518.html?spm=a2g0o.productlist.main.5.1d01650cl13e2R&algo_pvid=762fb99e-c5d1-4500-b20c-4e58680d8406&algo_exp_id=762fb99e-c5d1-4500-b20c-4e58680d8406-2&pdp_npi=4%40dis%21EUR%211.52%210.99%21%21%211.66%211.08%21%40211b698e17270244533038130e0875%2112000031767240671%21sea%21ES%210%21ABX&curPageLogUid=XbJANgp54fCJ&utparam-url=scene%3Asearch%7Cquery_from%3A)

### 2.4. Motores y Ruedas

Un par de motores de 12 Voltios y 170 rpm acoplados a dos ruedas. Es muy importante que ambos motores compartan eje para su correcto funcionamiento. El motor debe contener de un encoder para poder así calcular su velocidad. Es importante que el modelo de motor contenga seis cables para su conexión.

<p align="center">
  <img src="https://github.com/user-attachments/assets/2ee98bd9-2679-40c9-b8d8-08b3ecb06f15" />
</p>

<p align="center">
  Ilustración 5: Motor 12V
</p>


<p align="center">
  <img src="https://github.com/user-attachments/assets/aece01db-43fd-4d11-b567-12e5d417ef09" />
</p>

<p align="center">
  Ilustración 6: Vista Inferior
</p>

En la Ilustración 6 podemos observar cómo, efectivamente, los motores comparten eje de giro. Además, podemos ver que este robot dispone de dos ruedas libres.

[Conjunto Motor Rueda. Enlace de Compra](https://es.aliexpress.com/item/1005002865641537.html?spm=a2g0o.productlist.main.33.163414d6DKIVgR&algo_pvid=0aee269a-b062-4c68-a5bb-acf8336fdd3e&algo_exp_id=0aee269a-b062-4c68-a5bb-acf8336fdd3e-16&pdp_npi=4%40dis%21EUR%2131.43%2117.94%21%21%2134.26%2119.56%21%40211b61b017270242067222568e7f52%2112000022523233597%21sea%21ES%210%21ABX&curPageLogUid=r8yRQIituO1G&utparam-url=scene%3Asearch%7Cquery_from%3A)

### 2.5. Microcontrolador

Se hará uso de un microcontrolador Arduino MEGA 2560 (o compatible). El estudio de las especificaciones de dicha tarjeta se verá en los otros dos estudios restantes.

<p align="center">
  <img src="https://github.com/user-attachments/assets/8f8ae52c-96fb-41db-a396-3b96ba692813" />
</p>

<p align="center">
  Ilustración 7: Arduino MEGA 2560
</p>

[Pinout Arduino MEGA 2560](https://docs.arduino.cc/resources/pinouts/A000067-full-pinout.pdf)

[Datasheet Arduino MEGA 2560](https://docs.arduino.cc/resources/datasheets/A000067-datasheet.pdf)

### 2.6. Batería

La fuente de alimentación se compone de tres baterías 18650. Se necesitará un portabaterías para poder acoplarlas en la estructura. Para la carga, se hará uso de un cargador de baterías externo compatible, hará falta extraerlas del portabaterías para realizar la carga. Además, para el control de los niveles de batería, será necesario un sensor de batería.

<p align="center">
  <img src="https://github.com/user-attachments/assets/f325f298-ad70-4bbc-90f1-3bc4210fceee" />
</p>

<p align="center">
  Ilustración 8: Baterías 18650
</p>

[Sensor de Voltaje para Batería. Enlace de Compra](https://es.aliexpress.com/item/1005006385487339.html?spm=a2g0o.productlist.main.1.7b233d64zZ5iAk&algo_pvid=ba6fdb81-4963-4ede-abbd-f224da4d5a60&algo_exp_id=ba6fdb81-4963-4ede-abbd-f224da4d5a60-0&pdp_npi=4%40dis%21EUR%212.11%210.99%21%21%2116.25%217.62%21%40211b698e17270231774602299e0877%2112000037010681539%21sea%21ES%210%21ABX&curPageLogUid=2GRMrii9qhRJ&utparam-url=scene%3Asearch%7Cquery_from%3A)

### 2.7. Controlador de Potencia

El controlador de potencia, o también llamado Driver, que se usará será el L298N. Como se ha comentado anteriormente, se encargará de administrar las potencias necesarias a ambos motores.

<p align="center">
  <img src="https://github.com/user-attachments/assets/a5fc48d6-5416-4efb-a54b-57b644c88c3c" />
</p>

<p align="center">
  Ilustración 9: Driver L298N
</p>

[Driver L298N. Especificaciones](https://leantec.es/wp-content/uploads/2019/05/LEANTEC-Documentacion-L298N-Rojo.pdf)

[Driver L298N. Enlace de Compra](https://es.aliexpress.com/item/1005006208083845.html?spm=a2g0o.productlist.main.1.5ed1uhLluhLlxo&algo_pvid=627bfb07-62a7-4764-812f-7558d8f3469a&algo_exp_id=627bfb07-62a7-4764-812f-7558d8f3469a-0&pdp_npi=4%40dis%21EUR%212.60%210.79%21%21%2119.98%216.03%21%40211b6a7a17270235123022823eb537%2112000036321799392%21sea%21ES%210%21ABX&curPageLogUid=VzxCLLTfHQ8B&utparam-url=scene%3Asearch%7Cquery_from%3A)

### Displays, LEDs e Interruptores

Se hará uso de un voltímetro con el que controlaremos el nivel de batería del PIERO. Para un buen mantenimiento de las baterías es importante que el voltaje no baje nunca de 11 Voltios. 

<p align="center">
  <img src="https://github.com/user-attachments/assets/241682c7-52ec-45b3-a82f-b319abc17f3e" />
</p>

<p align="center">
  Ilustración 10: Voltímetro e Interruptor
</p>

[Voltímetro. Enlace de compra](https://es.aliexpress.com/item/32922905194.html?spm=a2g0o.productlist.0.0.68a01b0fJO4I1q&algo_pvid=6ce25351-2af0-47f8-851b-c49715d894c6&algo_expid=6ce25351-2af0-47f8-851b-c49715d894c6-29&btsid=0b0a050116013169608085056e72f7&ws_ab_test=searchweb0_0,searchweb201602_,searchweb201603_)

[LED RGB SMD. Enlace de Compra](https://es.aliexpress.com/item/32849750601.html?spm=a2g0o.cart.0.0.6ebc3c00IEMsyV&mp=1)

[Interruptor. Enlace de Compra](https://es.aliexpress.com/item/32512158330.html?spm=a2g0o.productlist.main.13.6e1aKaQbKaQbeF&algo_pvid=fe93358c-6c2f-43a5-aa6e-8d0ec75956bb&algo_exp_id=fe93358c-6c2f-43a5-aa6e-8d0ec75956bb-6&pdp_npi=4%40dis%21EUR%212.17%212.17%21%21%212.36%212.36%21%40211b61b017270240175427087e7e5a%2157340736654%21sea%21ES%210%21ABX&curPageLogUid=CmmV0BbefsnZ&utparam-url=scene%3Asearch%7Cquery_from%3A)

## 3. Preguntas

**1. ¿Porqué se usan ultrasonidos para medir distancias?** 

 Además de por su coste, el ultrasonido tiene un mayor ángulo de medición, por lo que se podrán detectar mas obstáculos.

**2. ¿Por dónde se alimenta el microcontrolador?**

Se puede alimentar de dos formas, haciendo uso del cable USB o mediante el pin Vin.

**3. ¿Por qué el motor debe tener 6 cables?**

Debido a que el motor contiene un codificador, necesitará dos pines para alimentar dicho codificador, dos pines para transmitir los datos del encoder y los dos últimos que se encargarán de alimentar el motor.

**4. ¿Cuál es el rango de visión cubre un ultrasonido?**

El sonar tiene aproximadamente un ángulo de visión de 15 grados.

**5. ¿Cuál es el rango de visión del láser?**

El láser propuesto es capaz de medir únicamente en línea recta, es decir, sólo detectará lo que se encuentre delante. Se podrían añadir más láseres en distintas direcciones para aumentar la visión. 

**6. ¿Qué ocurre si el voltaje baja de 11 Voltios?**

Hay que apagar inmediatamente el PIERO ya que en un rango de 5 minutos podría apagarse y estropear las baterías.

**7. ¿Cuánto puede durar encendido el robot?**

Puede durar alrededor de 3 horas y media.

**8. ¿Cómo se realizará la carga de las baterías?**

Mediante un cargador externo, es decir, habrá que extraer las baterías del portabaterías y enchufarlas a la corriente con dicho cargador.

**9. ¿En qué parte del microcontrolador se conectarán los sensores?**

Deberán conectarse a los pines analógicos ya que nos proporcionarán datos analógicos.

**10. ¿Y los motores?**

Deberá ser en los pines digitales que acepten señales PWM.