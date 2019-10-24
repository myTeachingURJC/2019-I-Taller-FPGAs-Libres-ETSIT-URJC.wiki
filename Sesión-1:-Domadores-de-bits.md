![](https://github.com/myTeachingURJC/2019-I-Taller-FPGAs-Libres-ETSIT-URJC/raw/master/wiki/Sesion-1/Portada/portada.png)

## Ficha

* **Fecha**: 17-oct-2019
* **Lugar**: L3-104
* **Horario**: 16h-18h
* **Actividades**: Practicar. Practicar. Practicar
* **Icestudio**: 0.5-nightly
* **Objetivos**: 
  * Domar a los bits, para que hagan lo que nosotros queremos
  * Entrada/salida de bits
  * Cables
  * Manipulación: Inversión de bits: Puerta NOT
  * Habilitación de circuitos: Puerta AND
  * Sensores de IR
  * Servos y zumbadores
  * Bombeo de bits
   
## Índice


* [Introducción](#introducci%C3%B3n)
* [Material](#material)
* [Cables y LEDs](#cables-y-leds)
  * [Reto 1: Encender un LED](#reto-1-encender-un-led)
    * [Explorando el ejemplo](#explorando-el-ejemplo)
    * [Navegación en Icestudio](#navegaci%C3%B3n-en-icestudio)
  * [Reto 2: Encender dos LEDs](#reto-2-encender-dos-leds)
    * [Practicando con el cableado](#practicando-con-el-cableado)
      * Ejercicio 2-1  
      * Ejercicio 2-2  
  * [Reto 3: Encendiendo un LED con etiquetas](#reto-3-encendiendo-un-led-con-etiquetas)  
* [Entradas y pulsadores](#entradas-y-pulsadores)  
  * [Reto 4: Pulsador controlando un LED](#reto-4-pulsador-controlando-un-led)
  * [Reto 5: Dos pulsadores controlando un LED cada uno](#reto-5-dos-pulsadores-controlando-un-led-cada-uno)
    * Ejercicio 5-1
* [Modificando un bit: NOT](#modificando-un-bit-not)
  * [Reto 6: Pulsador invertido](#reto-6-pulsador-invertido)
    * Ejercicio 6-1
  * [Reto 7: Dos LEDs en oposición de fase](#reto-7-dos-leds-en-oposici%C3%B3n-de-fase)
    * Ejercicio 7-1
* [Sensores de infrarrojos: IR](#sensores-de-infrarrojos-ir)
  * [Reto 8: Comprobando estado del IR en los LEDs](#reto-8-comprobando-estado-del-ir-en-los-leds)
  * [Reto 9: Sensor IR con Spiner y pulsadores](#reto-9-sensor-ir-con-spiner-y-pulsadores)
  * [Reto 10: Sensor IR: LEDs en oposición](#reto-10-sensor-ir-leds-en-oposici%C3%B3n)
* [Zumbador](#zumbador)
  * [Retro 11: Activando zumbador con IR y Spiner](#reto-11-activando-zumbador-con-ir-y-spiner)
* [Servos](#servos)
  * [Reto 12: Servobit a dos posiciones](#reto-12-servobit-servo-a-dos-posiciones)
  * [Reto 13: Servobit activado por sensor IR](#reto-13-servobit-activado-por-sensor-ir)
* [Bombeo de bits](#bombeo-de-bits)
  * [Reto 14: Bombeando bits al LEDs: Parpadeo](#reto-14-bombeando-bits-al-led-parpadeo)
  * [Reto 15: Cambiando la frecuencia](#reto-15-cambiando-la-frecuencia)
* [EXPERIMENTANDO con la frecuencia](#experimentando-con-la-frecuencia)
  * [Reto 16: Bajas frecuencias (<1Hz)](#reto-16-bajas-frecuencias--1hz)
  * [Reto 17: Parpadeo a 1Hz y Baja frecuencia: Corazones en paralelo](#reto-17-parpadeo-a-1hz-y-baja-frecuencia-corazones-en-paralelo)
  * [Reto 18: Corazón moviendo un servo](#reto-18-coraz%C3%B3n-moviendo-un-servo)  
  * [Reto 19: Parpadeo de un LED: Subiendo la frecuencia a 20Hz](#reto-19-parpadeo-de-un-led-subiendo-la-frecuencia-a-20hz)
  * [Reto 20: Escuchando tono de 60Hz: Pasando al sentido del oído](#reto-20-escuchando-tono-de-60hz-pasando-al-sentido-del-o%C3%ADdo)
  * [Reto 21: 8 LEDs parpadeando en paralelo a diferentes frecuencias](#reto-21-8-leds-parpadeando-en-paralelo-a-diferentes-frecuencias)
  * [Reto 22: 8 LEDs parpadeantes, zumbador y Servos en paralelo](#reto-22-8-leds-parpadeantes-zumbador-y-servo-en-paralelo)
* [Habilitando/deshabilitando circuitos: Puerta AND](#habilitandodeshabilitando-circuitos-puerta-and)
  * [Reto 23: Dos pulsadores y un LED](#reto-23-dos-pulsadores-y-un-led)
  * [Reto 24: Tiembre](#reto-24-timbre)
    * Ejercicio 24-1
    * Ejercicio 24-2
  * [Reto 25: Ráfaga de pitidos](#reto-25-r%C3%A1faga-de-pitidos)
  * [Reto 26: Ráfaga de pitidos controlada con IR](#reto-26-r%C3%A1faga-de-pitidos-controlada-con-ir)  
  * [Reto 27: Limpiaparabrisas con pulsador](#reto-27-limpiaparabrisas-controlador-con-pulsador)
* [RETO FINAL de la Sesión](#reto-final-de-la-sesi%C3%B3n)
* [Recursos](#recursos)
* [Notas sobre el taller](#notas-sobre-el-taller)
* [Autor](#autor)
* [Licencia](#licencia)
* [Créditos y agradecimientos](#cr%C3%A9ditos-y-agradecimientos)
* [Enlaces](#enlaces)

## Introducción

Esta es una **sesión interactiva**, en vivo. Iremos haciendo juntos diferentes circuitos, en orden de dificultad creciente para aprender los conceptos desde la práctica

El contenido de esta documentación es sólo el **Guión** que iremos siguiendo

## Material

Este es el material que **usaremos**, y que te **prestaremos** (aunque spiners sólo tenemos 3, que habrá que compartir entre todos)

![](https://github.com/myTeachingURJC/2019-I-Taller-FPGAs-Libres-ETSIT-URJC/raw/master/wiki/Sesion-1/images/Material.jpg)

* Placa FPGA Icezum Alhambra
* Sensor de Infrarrojos (IR)
* Zumbador
* Servo Futaba 3003
* Spiner

## Cables y LEDs

### Reto 1: Encender un LED

* Bit constante
* Pin de salida
* Síntesis del circuito 
* Cambiar pin de salida para ir hacia otro LED
* Cambiar pin de salida para ir hacia otra salida de la placa (D0, GP1...)

#### Explorando el ejemplo

* Añadir comentarios: Markdown
* Entrar en el bloque Bit 1
* código Verilog
* Pin de salida del bloque (verde)
* Edición del bloque

#### Navegación en Icestudio
* Zoom in/ Zoom-out
* Desplazamiento
* Selección de bloques
* Centrado del circuito: ctr-p1
* Pantallazo: ctrl-P

### Reto 2: Encender dos LEDs
* Copy & paste del reto 1
* NO PUEDE HABER DOS SALIDAS IGUALES!!
* Tampoco puede tirar dos cables a la misma salida
* IDEA: Dos circuitos en paralelo
* Colocar un bit 0 sobre un bit a 1
* Mostrar que se colocan unos bloques sobre otros para sustituir
* Borrar bloque 0
* Tirar un segundo cable
* Mover el cable

#### Practicando con el cableado

* **Ejercicio 2-1**: Encender 4 LEDs
* **Ejercicio 2-2**: Encennder 8 LEDs

### Reto 3: Encendiendo un LED con etiquetas

* Problema del cableado
* ¡Usamos etiquetas!
* Etiqueta entrada - etiqueta de salida
* Conexión etiqueta de salida a dos LEDs
* Dos etiquetas de salida iguales
* ¡Cuidado con el nombre etiquetas! si no coinciden: no es un error. Simplemente no hay conexión, igual que si los bloques están separados (En el TODO para versiones futuras)
* Cambio de color en etiquetas

## Entradas y pulsadores

### Reto 4: Pulsador controlando un LED

* Pin de entrada
* Pulsadores de entrada: SW1 y SW2
* Control directo del botón al LED
* No pulsado: entra un 0
* Pulsado: entra un 1
* Circuito **sin memoria**: el estado del LED depende del presente
* ¿Cómo se programaría esto en arduino?. Pensamiento secuencial

### Reto 5: Dos pulsadores controlando un LED cada uno

* Copy & paste del circuito
* ¡Dos circuitos en paralelo! ¡Independientes!
* **Ejercicio 5-1**: Conectar un pulsador a los LEDs pares (con la etiqueta Boton1). Conectar el otro pulsador a los LEDs impares (con la etiqueta Boton2)

## Modificando un Bit: NOT

Nuestra primera manipulación de bits: Puerta NOT. Un 1 se convierte en 0. Un 0 se convierte en 1

### Reto 6: Pulsador invertido
* Comportamiento inverso: LED encendido. Al apretar el pulsador se apaga
* La puerta NOT tiene 1 bit de entrada y 1 bit de salida
* Estos circuitos se especifican por su TABLA DE VERDAD

| Entrada | Salida (NOT) |
|---------|--------------|
|   0     |      1       |
|   1     |      0       |

* **Ejercicio 6-1**: Conecta el otro pulsador a otro LED, sin NOT, para comparar

### Reto 7: Dos LEDs en oposición de fase

* Circuito de un pulsador conectado a dos LEDs. Los LEDs siempre están en estados diferentes: cuando uno encendido, el otro apagado, y vice-versa
* **Ejercicio 7-1**: Con un único pulsador hacer que se enciendan los LEDs pares al apretarlo, y los impares al soltarlo

## Sensores de infrarrojos (IR)

### Reto 8: Comprobando estado del IR en los LEDs

* Conectar el sensor de IR a una entrada Dx (por ejemplo D0)
* Interruptor de alimentación de periféricos de la Icezum
* Ver con el móvil el emisor
* Tirar un cable a un LED para ver su funcionamiento
* Pruebas con la cinta aislante negra

### Reto 9: Sensor IR con spiner y pulsadores

* Conectar el IR a un LED
* Conectar los pulsadores a dos LEDs
* Tenemos 3 circuitos en paralelo funcionando
* Dar vueltas al spiner y apretar los pulsadores a la vez
* El spiner nos sirve como una bomba de bits

### Reto 10: Sensor IR: LEDs en oposición

* El estado 0/1 del IR en vez de representarlo con un led encendido/apagado, vamos a usar 2 LEDs en oposición
* Es lo mismo, pero se ven mejor los cambios

## Zumbador

### Reto 11: Activando zumbador con IR y spiner

* Conectamos el Sensor IR directamente al zumbador
* Al cambiar el estado del sensor escuchamos un "click" muy bajito, apenas audible: Es el movimiento de la membrana del zumbador
* Con el spiner podemos generar una señal cuadrada de mayor frecuencia: nos permite oir un tono, aunque muy muy grave
* Necesitamos bombear bits a mayor frecuencia para escuchar pitidos más agudos. Lo haremos más adelante

## Servos

### Reto 12: ServoBit: servo a dos posiciones

* Conectar un servo Futaba 3003 o compatible
* Colocar el elemento Servobit-90: Un servo que va a dos posiciones, según su bit de entrada
* Conectarlo a un pulsador
* Tiene un comportamiento combinacional, definido por esta tabla de verdad:

| Entrada | Servo      |
|---------|------------|
|   0     | Posición 1 |
|   1     | Posición 2 |

* El componente servoBit internamente tiene componentes más avanzados (que no hemos visto todavía) y que necesitan de la entrada del **reloj del sistema**. Es el cuadrado superior izquierdo que se encuentra en el componente. Está conectado al reloj del sistema, que es de **12Mhz**
* Jugar con el circuito. Observar que mientras se juega con el servo, el spiner y resto de componentes de los circuitos anteriores siguen funcionando: TODO VA EN PARALELO

### Reto 13: Servobit activado por sensor IR

* La posición la determina el estado del sensor IR
* Es un circuito combinacional: Sólo se preocupa del presente. No recuerda nada del pasado (no tiene memoria)
* Ejemplo de la barrera que se levanta al detectar presencia
* **Experimento**: Conectar la salida del servo al zumbador
* **Experimento**: Conectar la salida del servo al LED: cambio de intensidad
* **Experimento**: Ruleta Si/No con el spiner

## Bombeo de Bits

Para que las cosas se **muevan solas**, hay que **bombear bits**. Hasta ahora este bombeo lo hacíamos desde fuentes externas: un pulsador, el IR, el IR + spiner, etc...

### Reto 14: Bombeando bits al LED: Parpadeo

* Conexión de un corazón (Hz) a un LED
* Bombeamos bits constantemente: 0,1,0,1,0,1,0,1,0,1...
* **Ejercicio 14-1**: Dos LEDs parpadeando alternativamente (en oposición)

### Reto 15: Cambiando la frecuencia

* El corazón tiene un entrada en la parte superior: Es para introducir un parámetro
* ¡Ojo! Es un parámetro! Es constante. Una vez sintetizado y cargado queda fijado  
* Cambiamos la frecuencia a 2Hz, 4Hz... para probar

## EXPERIMENTANDO con la Frecuencia

Con los elementos que ya tenemos, podemos experimentar con muchas cosas. Antes de introducir más elementos lógicos, para a hacer experimentos de variación de la frecuencia

### Reto 16: Bajas frecuencias (< 1Hz)

* Cuando trabajamos con frecuencias menores a 1Hz, hablamos del periodo (T) en segundos
* Hacer un circuito con periodo 2:  1 segundo el LED encendido, y un segundo el LED apagado
* Usamos el corazón con unidades de segundos

### Reto 17: Parpadeo a 1Hz y Baja frecuencia: Corazones en paralelo

* Esto es hardware, las cosas van en paralelo. Coloquemos dos corazones, uno en Hz y otro en segundos. Van en paralelo  
* Nuestro LED parpadean a 1Hz será nuestra referencia


### Reto 18: Corazón moviendo un servo

* Corazón a 1Hz haciendo parpadear el LED7: Referencia
* Corazón de 4 segundos moviendo un servo en paralelo
* Probar con otros periodos
* Limpiaparabrisas :-)

### Reto 19: Parpadeo de un LED: Subiendo la frecuencia a 20Hz

* Circuito con el LED de referencia parpadeando a 1Hz
* Otro corazón de 1Hz haciendo parpadear otro LED
* Subir la frecuencia del segundo LED: 2, 4, 10... hasta 20Hz
* Seguir subiendo: 30, 40, 50, 60... ¿Qué ocurre? ¿Por qué deja de parpadear el LED?
* En realidad el LED sí que parpadea... pero.... ¡NO LO VEMOS! Hemos alcanzado la frecuencia máxima del ojo humano: unos 60Hz. A patir de esas frecuencias no notamos los parpadeos y cambios, y nos da la sensación de continuidad. Esa es en lo que se basan las pantallas y dispositivos electrónicos que nos muestran información
* ¿Y qué pasa con los **sistemas mecánicos**? Conectar un servo, que se mueva a 1Hz. Y subir la frecuencia...

### Reto 20: Escuchando tono de 60Hz. Pasando al sentido del oído 

* A partir de 50hz-60hz nuestro ojo todo lo verá igual. Ya no distinguimos
* ¿Qué pasa con el oido? Vamos a "escuchar" esa frecuencia de 50Hz por el zumbador
* Cuando te canses del pitido, usa el interruptor rojo para quitar la alimentación de los periféricos y que no suene (¡¡pero luego NO te olvides de activarlo en los siguientes ejemplos!!) :smile: 
* Sube la frecuencia... 100, 200, 500, 1000.... ¡Mola! ¿Hasta cuanto llega?
* A partir de 20KHz no se escucha nada (bueno, los perros sí) :smile: 

### Reto 21: 8 LEDs parpadeando en paralelo, a diferentes frecuencias

* ¡El hardware va en paralelo! Conecta los 8 LEDs a 8 corazones, con frecuencias diferentes
* Prueba por ejemplo las frecuencias 5,6,7,8,9,10,11,12
* Juega con otras....

### Reto 22: 8 LEDs parpadeantes, zumbador y servo en paralelo

* Al circuito anterior añadimos un pitido en el zumbador (1Khz), y el movimiento del servo (T=2 seg)

## Habilitando/Deshabilitando circuitos: PUERTA AND

Los bits los combinamos mediante puertas lógicas. Vamos a aprender la primera: puerta AND

### Reto 23: Dos pulsadores y un LED

* Colocamos una puerta AND. En sus entradas ponemos los dos pulsadores SW1 y SW2. A su salida un LED
* Aprieta los pulsadores y mira lo que ocurre
* Su comportamiento se describe mediante esta tabla de verdad:

| SW1 | SW2 | LED |
|-----|-----|-----|
|  0  |  0  | Apagado |
|  0  |  1  | Apagado |
|  1  |  0  | Apagado |
|  1  |  1  | Encendido |

* El LED se enciende si está apretado SW1 Y lo está también SW2. En el resto de casos el LED está apagado

### Reto 24: Timbre

* ¿y para qué nos sirve una AND? Pues para hacer que una señal digital PASE O NO PASE según lo que le diga otra señal digital. Es decir, la AND nos permite CONTROLAR Digitalmente el ENCENDIDO de algo. ¡ES UN INTERRUPTOR DIGITAL!
* Al apretar el botón, la señal de sonido pasa al zumbador. Cuando el botón NO está apretado, NO pasa
* **Ejercicio 24-1**: Alarma de presencia: Colocar el sensor de IR y hacer que cuando detecte algo, el sistema pite
* Podemos jugar a los super-mercados: imitando el escáner de la caja :smile: 
* Este mismo circuito nos sirve como tam-tam electrónico: generar pitidos con las manos :smile: 
* Pero también nos sirve para poner el spiner.... y "escuchar" la velocidad a la que se mueve...
* Este también es el principio de funcionamiento de un enconder, que permite conocer la posición y la velocidad de un motor
* **Ejercicio 24-2**: Alarma de objeto robado. Mientras se detecta un objeto, no hay sonido. Si el objeto se sustrae, la alarma suena

### Reto 25: Ráfaga de pitidos

* Usar un corazón de 1Hz para habilitar/deshabilitar el sonido
* Cambiar la velocidad de la ráfaga de pitidos: 1hz, 2, 4...10

### Reto 26: Ráfaga de pitidos controlada con IR

* ¿Cómo hacemos que esta ráfaga se habilite/deshabilite según un IR externo?
* Añadimos otra AND de habilitación

### Reto 27: Limpiaparabrisas controlador con pulsador

* Al dejar apretado el pulsador, el servo se tiene que mover periódicamente de izquierda a derecha, simulado el limpiaparabrisas de un coche

## RETO FINAL DE LA sesión

* **Alarma de sustracción de un objeto**, mejorada:  Un **sensor de IR** velará por un objeto, para que nadie se lo lleve. Si en algún momento se retira el objeto, deberá **sonar una alarma acústica** que consiste en una **ráfaga** de pitidos de **2Khz**, alternada con silencios, a la frecuencia de **10Hz**. Además, al sustraerse el objeto, un **servo** oscilará de un lado a otro, a la frecuencia de 1Hz. En todo momento, habrá **dos leds** parpadeando alternativamente, a la frecuencia de 2Hz, que están avisando de que la alarma está activada

## Recursos

Si no has podido asistir al taller, en estos enlaces encontrarás ejemplos e información sobre lo que hemos hecho en esta sesión del taller:

* [Todos los ejemplos que se han hecho están subidos al repositorio](https://github.com/myTeachingURJC/2019-I-Taller-FPGAs-Libres-ETSIT-URJC/tree/master/wiki/Sesion-1/Retos)
* [Videoblog 28: Etiquetas en Icestudio](https://github.com/Obijuan/videoblog/wiki/Cap%C3%ADtulo-28:-Etiquetas-en-Icestudio)
* [Tutorial 4: Mi primer circuito. Encendiendo un LED](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/V%C3%ADdeo-4:-Mi-primer-circuito.-Encendiendo-un-led)
* [Tutorial 5: Bombeando bits](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/V%C3%ADdeo-6:-Bombeando-bits)
* [Tutorial 7: Manipulando Bits: Puerta NOT](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/V%C3%ADdeo-7:-Manipulando-bits.-Puerta-NOT)
* [Tutorial 9: Pulsadores y entradas](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/Video-9:-Pulsadores-y-entradas)
* [Tutorial 10: Servobit](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/V%C3%ADdeo-10:-ServoBit)
* [Tutorial 11: Puerta AND: Habilitando circuitos](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/V%C3%ADdeo-11:-Puerta-AND.-Habilitando-circuitos)
* [Tutorial 13: Periféricos: LEDs externos y zumbadores](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/VIDEO-13:-Perif%C3%A9ricos:-Leds-externos-y-zumbadores)
* [Tutorial 16: Sensores de infrarrojos (IR)](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/VIDEO-16:-Sensores-de-Infrarrojos-(IR))
* [Tutorial 18: Bloques con parámetros](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/V%C3%ADdeo-18:-Bloques-con-par%C3%A1metros)


## Notas sobre el taller

* (Notas tomadas durante el taller: bugs, problemas, faqs, etc...)

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Portada/logos-urjc-gsyc-peloto.png)


