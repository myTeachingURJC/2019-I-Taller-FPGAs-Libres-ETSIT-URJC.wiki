![](https://github.com/myTeachingURJC/2019-I-Taller-FPGAs-Libres-ETSIT-URJC/raw/master/wiki/Sesion-2/Portada/portada.png)

## Ficha

* **Fecha**: 24-oct-2019
* **Lugar**: L3-104
* **Horario**: 16h-18h
* **Actividades**: Practicar. Practicar. Practicar
* **Icestudio**: 0.5-nightly
* **Objetivos**: 
  * Puertas lógicas
  * Multiplexores
  * Decodificadores
  * Transporte de números en buses
  * Recepción serie de números
  * Lectura de valores analógicos
  * Operaciones simples con números: Comparaciones
   
## Índice

* [Introducción](#introducci%C3%B3n)
* [Material](#material)
* [Puerta OR](#puerta-or)
  * [Reto 1: Encendiendo un LED con dos pulsadores](#reto-1-encendiendo-un-led-con-dos-pulsadores)
  * [Reto 2: Barrera de acceso con IR y pulsador](#reto-2-barrera-de-acceso-con-ir-y-pulsador)
    * Ejercicio 2-1
* [Multiplexores](#multiplexores)
  * [Reto 3: Dos LEDs parpadeando a diferentes frecuencias](#reto-3-dos-leds-parpadeando-a-diferentes-frecuencias)  
  * [Reto 4: Parpadeo de un LED a dos velocidades: Lento y rápido](#reto-4-parpadeo-de-un-led-a-dos-velocidades-lento-y-r%C3%A1pido)  
    * Ejercicio 4-1
    * Ejercicio 4-2
  * [Reto 5: Sirena de policía](#reto-5-sirena-de-polic%C3%ADa)  
  * [Reto 6: Sirena activada por pulsador](#reto-6-sirena-activada-por-pulsador)  
    * Ejercicio 6-1
    * Ejercicio 6-2
* [Buses y números](#buses-y-n%C3%BAmeros)  
  * [Reto 7: Mostrando un número en los LEDs](#reto-7-mostrando-un-n%C3%BAmero-en-los-leds)  
  * [Reto 8: Mostrando un número k definido con parámetro](#reto-8-mostrando-un-n%C3%BAmero-k-definido-con-par%C3%A1metro)  
  * [Reto 9: Multiplexado de dos números](#reto-9-multiplexado-de-dos-n%C3%BAmeros)  
  * [Reto 10: Secuencia de dos estados en los LEDs](#reto-10-secuencia-de-dos-estados-en-los-leds)  
  * [Reto 11: Secuencia de dos estados en el brillo de los LEDs](#reto-11-secuencia-de-dos-estados-en-el-brillo-en-los-leds)  
* [Fuentes de números](#fuentes-de-n%C3%BAmeros)  
  * [Reto 12: Recepción serie de números](#reto-12-recepci%C3%B3n-serie-de-n%C3%BAmeros)  
  * [Reto 13: Establecer nivel de brillo desde el PC](#reto-13-establecer-nivel-brillo-desde-pc)  
  * [Reto 14: Lectura del potenciómetro](#reto-14-lectura-del-potenci%C3%B3metro)  
  * [Reto 15: Establecer el brillo con el potenciómetro](#reto-15-establecer-el-brillo-con-el-potenci%C3%B3metro)  
* [Operaciones con números](#operaciones-con-n%C3%BAmeros)  
  * [Reto 16: Detección de un número](#reto-16-detecci%C3%B3n-de-un-n%C3%BAmero)  
    * Ejercicio 16-1
  * [Reto 17: Pitido controlado desde el teclado del PC](#reto-17-pitido-controlado-desde-el-teclado-del-pc)  
  * [Reto 18: Cuantización del potenciómetro en 8 niveles](#reto-18-cuantizaci%C3%B3n-del-potenci%C3%B3metro-en-8-niveles)  
  * [Reto 19: Pitar cuando potenciómetro alcance nivel 4](#reto-19-pitar-cuando-potenci%C3%B3metro-alcance-nivel-4)
  * [Reto 20: Decodificador de 3 a 8 en LEDs](#reto-20-decodificador-de-3-a-8-en-leds)  
  * [Reto 21: Nivel de luz](#reto-21-nivel-de-luz)  
* [Reto final de sesión](#reto-final-de-sesi%C3%B3n-crazy-sound-box)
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

Este es el material que **usaremos**, y que te **prestaremos** 

* Potenciómetro
* Sensor de Luz (LDR)

## Puerta OR

### Reto 1: Encendiendo un LED con dos pulsadores
* Funcionamiento de la puerta OR
* LEDs parpadeando alternativa en paralelo con la puerta OR. Esto es hardware. Las cosas van en paralelo sin problemas

### Reto 2: Barrera de acceso con IR y pulsador

* El servo levanta una barrera cuando detecta el IR o bien manualmente al apretar un botón
* **Ejercicio 2-1**: Hacer que se levante también al apretar cualquier de los 2 botones y que se active el IR

## Multiplexores

Los **multiplexores** son componentes **combinacionales importantísimos**. Nos permiten **seleccionar** qué canal de datos llevar a la salida. Se usan cuando hay **varias fuentes de datos**, pero un único dispositivo donde mostrarlas. No se pueden mostrar todas las a la vez: hay que seleccionar en cada momento cuál se muestra

### Reto 3: Dos LEDs parpadeando a diferentes frecuencias

* Circuito preliminar para entender el multiplexor
* Dos canales de datos: Bombeo lento de bits (parpadeo lento) y Bombeo rápido (parpadeo rápido)

### Reto 4: Parpadeo de un LED a dos velocidades: Lento y rápido
* Usando un mux 2:1 haremos que un LED parpadee a dos velocidades, según el estado del pulsador SW1  
* (En paralelo dejamos los dos leds alternativos)  
  * **Ejercicio 4-1**: Limpiaparabrisas a dos velocidades: Que el servo se mueve con periodo 2 segundos. Al apretar el pulsador que lo haga al doble: periodo de 1 seg (1 Hz)  
  * **Ejercicio 4-2**: Hacer sonar el zumbador a 2 frecuencias, que cambian al apretar el pulsador

### Reto 5: Sirena de Policía

* Si en vez de usar el pulsador para hacer un cambio manual del mux, usamos un corazón, el cambio será automático, asignando un tiempo a cada canal  
* Esto nos permite generar una sirena de 2 tonos

### Reto 6: Sirena activada por pulsador

* Haremos que la sirena sólo suene al apretar el pulsador, usando una pueta AND
* **Ejercicio 6-1**: Usando un IR, convertir el circuito en una alarma que se activa al detectar la presencia de alguien
* **Ejercicio 6-2**: Convertir el sistema en un sistema de vigilancia de un objeto. Si alguien lo sustrae, salta la alarma

## Buses y números

En los circuitos digitales trabajamos con **bits**. En vez de usar bits aislados los podemos **agrupar** para formar **números**. Están formados por varios bits, pero los tratamos como un único número. Para transportarlos de una parte del circuito a otra, usamos los BUSES

### Reto 7: Mostrando un número en los LEDs

* Vamos a sacar por los LEDs el **número 170** (0xAA en hexadecimal). Este número en binario es **10101010**. En vez de trabajar con bits aislados, lo trabamos como un único elemento, que se transporta por un cable de bus
* Para agrupar los LEDs en un **grupo de 8 bits**, usamos el prefijo **[7:0]** al definir el nombre del puerto de salida
* Tiramos un cable normal, pero ahora saldrá más gordo: Es un bus de 8 bits

### Reto 8: Mostrando un número k definido con parámetro

* Con el parámetro establecemos el número que queramos
* Por defecto la base es decimal, pero se puede utilizar binario o hexadecimal
  * Ej. 'hFF, 'b1111_1111

### Reto 9: Multiplexado de dos números

* Sacar por los LEDs un número u otro en función del pulsador. Multiplexor de 2:1 de 8 bits
* Usar por ejemplo los números: 0xAA y 0x55
* Probar con el IR en vez de con el botón

### Reto 10: Secuencia de dos estados en los LEDs

* La secuencia la determinan los dos números de la entrada del mul
* La selección la realiza un corazón

### Reto 11: Secuencia de dos estados en el brillo en los LEDs

* Variar el brillo de los LEDs entre 100 y 10: Componente LED/08-bits/Brillo-8

## Fuentes de números

Para trabajar con números necesitamos **componentes** que nos devuelvan números. En los ejemplos anteriores hemos usado números constantes como fuentes

### Reto 12: Recepción Serie de números

* Mostrar los números recibidos por el puerto serie en los LEDs
* Configurar las opciones correctas en el scriptcommunicator: Settings/Console

### Reto 13: Establecer nivel brillo desde PC

* Usar el numero recibido por el puerto serie como nivel de intensidad de brillo: 0 - 255

### Reto 14: Lectura del potenciómetro

* En la Icezum Alhambra hay un conversors A/D fuera de la FPGA, conectada por el bus I2C
* Podemos leer un valor analógico, de 8bits (0 - 255)
* Conectar el potenciómetro a los LEDs
* ¡OJO! Bug en icestudio 0.5 al establecer la señal ADC-SCL: Poner otro valor cualquiera primero y luego adc-scl

### Reto 15: Establecer el brillo con el potenciómetro

* Modificar el brillo de todos los LEDs con el potenciómetro

## Operaciones con números

Los circuitos digitales realizan operaciones con números: sumas, restas, comparaciones, etc...

### Reto 16: Detección de un número

* Circuito que pita cuando el número recibido por el puerto serie es uno concreto: por ejemplo el 123. El número recibido se saca por los LEDs, para comprobar que funciona bien...
* Ejercicio 16-1: Modificarlo para pite al recibirlo del potenciómetro, en vez del puerto serie. Escucha que no es un valor constante: es por el ruido: pequeñas oscilaciones en la señal analógica

### Reto 17: Pitido controlado desde el teclado del PC

* Cambiamos el código para que pite al recibir el carácter '1' por el puerto serie
* Ejercicio 17-1: Modificar el programa anterior para que al recibir la tecla '2' se cambie la posición del servo
* NOTA: En el ejercicio 17-1, si se mueve el servo mientas pita, deja de pitar. Es un circuito combinacional... no recuerda. Ya veremos cómo hacer que SI recuerde

### Reto 18: Cuantización del potenciómetro en 8 niveles

* El conversor A/D es de 8 bits: representamos el valor del potenciómetro en 256 niveles
* Si nos quedamos sólo con los 3 bits de mayor peso, detectamos sólo 8 niveles: el potenciómetro es menos sensible
* Usamos un separador de bus, para quearnos con los 3 bits de mayor peso
* Mostrar el nivel en los 3 LEDs de menor peso: 0,1 y 2

### Reto 19: Pitar cuando potenciómetro alcance nivel 4

* Ahora el ruido no afecta tanto: podemos conseguir que suene el zumbador cuando el potenciómetro vale 4 (es el nivel 128)

### Reto 20: Decodificador de 3 a 8 en LEDs

* El decodificador activa uno y sólo unos de los 8 bits
* Decodificar los 3 bits de mayor peso del potenciómetro (ejecicio anterio) para mostrar el nivel (0-7) en los LEDs

### Reto 21: Nivel de Luz

* Probar el circuito anterior conectando un sensor de luz en vez del potenciómetro

## Reto Final de Sesión: Crazy sound box

Como reto final de la sesión vamos a hacer un popurrí de cosas aprendidas para jugar con el sonido. Es un circuito capaz de hacer sonar las 7 notas musicasles: del do al si, y tambień silencio (8 en total)

* La nota llega través de un bus de 8 bits de dos fuentes: el puerto serie o el potenciómetro. Un pulsador selecciona esta fuente: 0: Puerto serie, 1-Potenciómetro
* Los 3 bit de menor peso del dato que llega seleccionan la nota a tocar: 0: Silencio, 1-Do, 2-Re, 3-Mi, 4-FA, 5-Sol, 6-La, 7-Si
* El sensor de IR habilita/deshabilita el sonido. Cuando no hay objeto delante: sonará la nota correspondiente. Cuando hay objeto bloquea el sonido
* Si la nota recibida es un RE o un SOL el servo cambia de posición. En el resto de notas permanece en la posición de reposo
* En los LEDS 7-4 habrá una secuencia de dos estados, a una frecuencia de 1Hz
* En los LEDs 0 - 2 se muestra en binario la nota actual

### Frecuencias de las notas

| Nota | Frec (Hz) |
|------|-----------|
|  DO  |  523      |
|  RE  |  587      |
|  MI  |  659      |
|  FA  |  698      |
| SOL  |  784      |
| LA   |  880      |
| SI   |  988      |
 


## Recursos

Si no has podido asistir al taller, en estos enlaces encontrarás ejemplos e información sobre lo que hemos hecho en esta sesión del taller:

* [Todos los ejemplos que se han hecho están subidos al repositorio](https://github.com/myTeachingURJC/2019-I-Taller-FPGAs-Libres-ETSIT-URJC/tree/master/wiki/Sesion-2/Retos)  
* [Tutorial 17: Puertas lógicas: OR](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/V%C3%ADdeo-4:-Mi-primer-circuito.-Encendiendo-un-led)  
* [Tutorial 14: Mezclando circuitos: Multiplexor](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/VIDEO-14:-Mezclando-circuitos:-Multiplexor)  
* [Tutorial 19: Circuitos combinacionales](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/V%C3%ADdeo-19:-Circuitos-combinacionales)  
* [Tutorial 20: Buses y números](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/V%C3%ADdeo-20:-Buses-y-n%C3%BAmeros)  
* [Tutorial 29: Registros y comparadores](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/V%C3%ADdeo-29:-Registros-y-comparadores)
* [Tutorial 30: Puerto serie](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/V%C3%ADdeo-30:-Puerto-serie)  
* [Cuadérno técnico de FPGAs libres 4: Control de LEDs](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT.4:-Control-de-LEDs)  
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


