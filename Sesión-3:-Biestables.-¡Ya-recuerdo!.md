![](https://github.com/myTeachingURJC/2019-I-Taller-FPGAs-Libres-ETSIT-URJC/raw/master/wiki/Sesion-3/Portada/portada.png)

## Ficha

* **Fecha**: 31-oct-2019 :skull:
* **Lugar**: L3-104
* **Horario**: 16h-18h
* **Actividades**: Practicar. Practicar. Practicar
* **Icestudio**: 0.5.1-nightly
* **Objetivos**: 
  * Comprender la aplicación de los Biestables RS: notificaciones
  * ¿Cuándo ocurren los eventos?: Tics
  * Aprender a usar los temporizadores
  * Contar eventos: contadores
  * Uso de los biestables T
  * Capturando bits: Biestables D
   
## Índice

* [Introducción](#introducci%C3%B3n)
* [Biestables RS](#biestables-rs)
  * [Reto-01: Detección de presencia con IR](#reto-1-detecci%C3%B3n-de-presencia-con-ir)  
  * [Reto-02: Detectar si alguien ha entrado en la sala](#reto-2-detectar-si-alguien-ha-entrado-en-la-sala)  
  * [Reto-03: Alarma persistente de presencia](#reto-3-alarma-persistente-de-presencia)  
    * Ejercicio 3-1
  * [Reto-04: Barrera de acceso activada por pulsadores](#reto-4-barrera-de-acceso-activada-por-pulsadores)  
  * [Reto-05: Barrera de acceso controalda por Botón e IR](#reto-5-barrera-de-acceso-controlada-por-bot%C3%B3n-e-ir)  
  * [Reto-06: Apertura de caja fuerte con código de 8 bits](#reto-6-apertura-de-caja-fuerte-con-c%C3%B3digo-de-8-bits) 
  * [Reto-07: Control de alarma con las teclas 1 (on) y 2 (off)](#reto-7-control-de-alarma-con-las-teclas-1-on-y-2-off)   
  * [Reto 8: Control de 3 elementos: Baliza, Alarma, servo](#reto-8-control-de-3-elementos-baliza-alarma-servo)  
* [Tics](#tics)
  * [Reto 9: Bloque pulsador](#reto-9-bloque-pulsador)  
  * [Reto 9-BIS: LED TROLL](#reto-9-bis-led-que-nos-trolea) :trollface: 
* [Temporizadores](#temporizadores)
  * [Reto 10: Encender un LED durante 3 segundos](#reto-10-encender-un-led-durante-3-segundos)  
  * [Reto 11: Pitidos cortos con pulsador](#reto-11-pitidos-cortos-con-pulsador)  
  * [Reto 12: Pitidos cortos con IR y pulsador](#reto-12-pitidos-cortos-con-ir-y-pulsador)  
  * [Reto 13: LED pulsante con sonido](#reto-13-led-pulsante-con-sonido)  
  * [Reto 14: Feedback acústico de teclas por puerto serie](#reto-14-feedback-ac%C3%BAstico-de-teclas-por-puerto-serie)  
  * [Reto 15: Tocando las notas DO-RE-MI con teclas](#reto-15-tocando-las-notas-do-re-mi-con-teclas)  
* [Contando tics](#contando-tics)
  * [Reto 16: Supermercado: Contando los productos escaneados](#reto-16-supermercado-contando-los-productos-escaneados)  
  * [Reto 17: Ruleta de 8 posiciones](#reto-17-ruleta-de-8-posiciones)  
  * [Reto 18: Contador de vueltas del spiner](#reto-18-contador-de-vueltas-del-spiner)  
* [Biestables de cambio](#biestables-de-cambio)  
  * [Reto 19: Encendido/apagado con un único pulsador](#reto-19-led-encendidoapagado-con-un-%C3%BAnico-pulsador)  
* [Biestable D](#biestables-d)  
  * [Reto 20: Captura de un bit](#reto-20-captura-de-un-bit)  
  * [Reto 21: Desplazamiento de un bit por los LEDs](#reto-21-desplazamiento-de-un-bit-por-los-leds)  
  * [Reto 22: Bit en bucle](#reto-22-bit-en-bucle)  
* [Recursos](#recursos)
* [Notas sobre el taller](#notas-sobre-el-taller)
* [Autor](#autor)
* [Licencia](#licencia)
* [Créditos y agradecimientos](#cr%C3%A9ditos-y-agradecimientos)
* [Enlaces](#enlaces)

## Introducción

Esta es una **sesión interactiva**, en vivo. Iremos haciendo juntos diferentes circuitos, en orden de dificultad creciente para aprender los conceptos desde la práctica

El contenido de esta documentación es sólo el **Guión** que iremos siguiendo

## Biestables RS

Los biestables **almacenan 1 bit** de información. Puede ser un **dato** o un **flag** para ayudarnos a recordar un evento ocurrido. Precisamente para esta función de **recordar eventos pasados** usamos el **biestable RS**

### Reto 1: Detección de presencia con IR

* En la entrada de una sala, colocamos un sensor de presencia. Conectamos un IR directamente a un LED
* Es un circuito combinacional: me informa de lo que está pasando ahora. Podmeos sabe si hay una persona entrando en la sala ahora...
* Pero si el LED está apagado... y no hemos estado mirándolo todo el tiempo... ¿Podríamos saber si alguien ha entrado en la sala?
* Sólo puedes hacer afirmaciones sobre el presente: en este momento NO hay nadie entrando en la sala

### Reto 2: Detectar si alguien ha entrado en la sala

* ¿Cómo podemos saber si alguien YA ha entrado en la sala?
* Colocamos un biestable RS
* Si alguien entra en la sala... lo recuerda
* Para que deje de recordar apretamos el pulsador sw1 (reset)

### Reto 3: Alarma persistente de presencia

* Si se detecta un introso, la alarma se dispara. Se queda sonando hasta que se rearme la alarma
* Usar el componente Varios/Accesorios/sirena
* Añadir después el componente Baliza-2
* Añadir la oscilación de un servo
* Idea: **Bit de ESTADO**. Alarma disparado o no. En función de ese bit se activan las salidas
* **Ejercicio 3-1**: ¿Qué cambios hay que hacer para que se convierta en una alarma detectora de objetos robados?. Al sustrar el objeto, se dispara la alarma

### Reto 4: Barrera de acceso activada por pulsadores

* Con el pulsador SW1 la barrera de acceso se levanta  
* Con el pulsador SW2 la barrera de acceso se baja  

### Reto 5: Barrera de acceso controlada por botón e IR
* Cambiar SW2 por un sensor de IR. Se baja la barrera automáticamente cuando el coche ha entrado en el recinto

### Reto 6: Apertura de caja fuerte con código de 8 bits

* El número (de 8 bits) recibido por el puerto serie se usa para abrir una caja fuerte (servo)
* Para cerrarla hay que enviar un código incorrecto y apretar el botón de rearme

### Reto 7: Control de Alarma con las teclas '1' (on) y '2' (off)
* Al apretar la tecla  '1', la alarma lumínica (baliza) se activa. Con la tecla '2' se apaga

### Reto 8: Control de 3 elementos: Baliza, Alarma, Servo

* Con las teclas '1' y '2' se activa/desactiva la Baliza
* Con las teclas 'q' y 'w' se activa/desactiva la alarma
* Con las teclas 'a' y 's' se activa/desactiva la oscilación del servo (a 1Hz)

## Tics

* **Tics**: Pulsos de periodo mínimo (igual al del reloj del sistema) que usamos para indicuar **CUANDO** ha ocurrido un evento
* Generadores de tics:  Pulsador, IR, Corazón, Puerto serie...  
* Para otros periféricos: Detectores de flanco

### Reto 9: Bloque pulsador

* Soluciona los problemas de la meta-estabilidad y los rebotes
* Salida de estada: Cómo está el pulsador ahora: pulsado/no pulsado
* Salida de tic: Cuándo se ha pulsado

### Reto 9-BIS: LED que nos trolea
* Usar un biestable RS. En su entrada set conectamos un corazón de tics de 2000ms
* El Pulsador se conecta a reset
* Con el pulsador apagamos el led, pero en un intervalo de 0-2seg se volverá a encender... :trollface: 

## Temporizadores

Los temporizadores **cuentan tiempo**. Se activan al recibir un **tic**. Cuando trancurre el tiempo producen un tic de finalización. Tiene una salida que indica su estado: Activos o no

### Reto 10: Encender un LED durante 3 segundos

* Al apretar el pulsador se enciende el LED durante 3 segundos y luego se apaga automáticamente

### Reto 11: Pitidos cortos con pulsador

* Emitir un pitidio de 100ms cada vez que se aprieta el pulsador

### Reto 12: Pitidos cortos con IR y pulsador

* Emitir pitidos de 100ms cada vez que se aprieta el pulsador o se activa el sensor de IR

### Reto 13: Led pulsante con sonido

* Sonido como el de los hospitales, que se muestre por un led también
* Corazón de tics + temporizador

### Reto 14: Feedback acústico de teclas por puerto serie

* Mostrar las teclas recibidos por los LEDs
* Por cada tecla recibida, emitir un pitido de feedback (20ms)

### Reto 15: Tocando las notas DO-RE-MI con teclas

* Mini órgano electrónico que reproduce las notas Do-Re-Mi al recibir los números 1,2 y 3 en sus dos bits de menor peso del dato recibido (por ello funciona con las teclas 1,2 y 3, entre otras)

## Contando tics

Cada vez que ocurre un evento, se emite un "tic". Con los contadores podemos contador la cantidad de tics que se producen

### Reto 16: Supermercado: contando los productos escaneados

* Juego del supermercado. El Sensor IR se usa para escanear objetos. Cada vez que se escanea uno, se incrementa un contador de 4 bits, que se muestra por los LEDs. Podemos ver la cuenta en binario

### Reto 17: Ruleta de 8 posiciones

* Al tirar el spiner (ruleta) se mueve el LED. El LED encendido puede caer en cualquiera de los bits: 0 - 7
* ¡Hagan sus apuestas! :smile: 

### Reto 18: Contador de vueltas del spiner

* El spiner tiene 3 brazos... hay que contar 3 para saber que ha dado una vuelta completa
* 2 contadores encadenados

## Biestables de cambio

Los **biestables T** (o de cambio) son similares a los RS, salvo que sólo tiene **una entrada**. El primer tic que llega lo enciende, el segundo lo apaga. Con cada tic **cambia de estado**

### Reto 19: LED encendido/apagado con un único pulsador

* Conectar el pulsador a un biestable de cambio (biestble T), que controla un LED 
* Aprietas una vez: se enciende LED
* Aprietas otra vez: se apaga LED

## Biestables D

Los bietables D almacenan un dato. Lo captura cuando se recibe un tic en su entrada load

### Reto 20: Captura de un bit

* Ejemplo "hola mundo" de manejo del biestable D: captura de un bit

### Reto 21: Desplazamiento de un bit por los LEDs

* El bit pasa de un biestable a otro cada vez que se aprieta el pulsador

### Reto 22: Bit en bucle

* El bit pasa de un biestable a otro. Cuando llega al final vuelve al comienzo
* Usamos un corazon de tics para que el desplazamiento sea automático

## Recursos

Si no has podido asistir al taller, en estos enlaces encontrarás ejemplos e información sobre lo que hemos hecho en esta sesión del taller:

* [Todos los ejemplos que se han hecho están subidos al repositorio](https://github.com/myTeachingURJC/2019-I-Taller-FPGAs-Libres-ETSIT-URJC/tree/master/wiki/Sesion-2/Retos)  
* [Tutorial 25: Biestables y notificaciones](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/V%C3%ADdeo-25:-Biestables-y-notificaciones)  
* [Tutorial 26: Tiempo, tics y Temporizadores](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/V%C3%ADdeo-26:-Tiempo,-tics-y-temporizadores)  
* [Tutorial 27: Contando tics](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/V%C3%ADdeo-27:-Contando-eventos)  
* [Tutorial 28: Biestables de datos y cambio](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/V%C3%ADdeo-28:-Biestables-de-datos-y-cambio)  
* [Tutorial 29: Registros y comparadores](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/V%C3%ADdeo-29:-Registros-y-comparadores)  

TODO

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


