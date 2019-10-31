![](https://github.com/myTeachingURJC/2019-I-Taller-FPGAs-Libres-ETSIT-URJC/raw/master/wiki/Sesion-0/Portada/portada.png)

## Ficha

* **Fecha**: 10-oct-2019
* **Lugar**: L3-104
* **Horario**: 16h-18h
* **Actividades**: Entrega de placas. Instalación de Icestudio. Comprobación que esté funcionando
* **Objetivos**: Que esté todo listo para poder empezar con la sesión 1 la siguiente semana. En otros talleres se ha perdido mucho tiempo con la intalación, por eso hemos preparado esta sesión 0. Habrá muchos que lo instaléis muy rápidamente. Os podréis ir y nos vemos en la sesión 1. Cualquier problema que surga, no hay problema. Tenemos una semana entera para solucionarlo :-)

## Índice

* [Listado de inscritos al taller](#listado-de-inscritos-al-taller)  
* [Material que debes traer](#material-que-debes-traer)  
* [Instalación de Icestudio](#instalaci%C3%B3n-de-icestudio)  
* [Instalaciones adicionales](#instalaciones-adicionales)  
* [Tests de validación](#tests-de-validaci%C3%B3n)
* [Recursos](#recursos)
  * [Para iniciarse](#para-iniciarse)  
  * [Nivel medio](#nivel-medio)  
  * [Icestudio](#icestudio)  
  * [VideoBlogs](#videoblogs)
* [Notas sobre el taller](#notas-sobre-el-taller)
* [Autor](#autor)
* [Licencia](#licencia)
* [Créditos y agradecimientos](#cr%C3%A9ditos-y-agradecimientos)
* [Enlaces](#enlaces)

## Listado de inscritos al taller

| Num | Nombre | Placa | Servo | IR | Zumb. | Pot | LDR | Recogida |
|-----|--------|-------|-------|----|----------|-----|-----|-------|
| 1   | Javier De La Canóniga Carbajo | :heavy_check_mark: |:heavy_check_mark:  | :heavy_check_mark:|:heavy_check_mark: | :heavy_check_mark:| :heavy_check_mark: | :heavy_check_mark: | 
| 2   | Nacho Cruz de la Haza | :heavy_check_mark:  | :heavy_check_mark: | :heavy_check_mark:|:heavy_check_mark: | :heavy_check_mark:| :heavy_check_mark: |  | 
| 3   | Sergio Valenzuela Velasco | :heavy_check_mark: | :heavy_check_mark:|:heavy_check_mark: |:heavy_check_mark: |:heavy_check_mark: |:heavy_check_mark:  | :heavy_check_mark: | 
| 4   | Fernando González Ramos | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:| :heavy_check_mark:|:heavy_check_mark: | :heavy_check_mark: |  | 
| 5   | Vidal	Perez Bohoyo  | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:| :heavy_check_mark:| :heavy_check_mark: | :heavy_check_mark:  |  | 
| 6   | Iván	López Broceño | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:| :heavy_check_mark:| |:heavy_check_mark:  |  | 
| 7   | John	Amachi Cielo  | :heavy_check_mark: |  | | | |  |  | 
| 8   | Jhon Alejandro Delgado Lasprilla | :heavy_check_mark:  |  | | | |  |  | 
| 9   | David Santiago Medina Altamirano |:heavy_check_mark: |:heavy_check_mark: |:heavy_check_mark: |:heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:  | :heavy_check_mark:  | 
| 10  | Adrián Cabello Garrido | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:|:heavy_check_mark: | |  |  | 

## Control de asistencia (para la asignación de créditos)

| Num | Nombre | S0| S1 | S2 | S3 |
|-----|--------|---|----|----|----|
| 1   | Javier De La Canóniga Carbajo | :heavy_check_mark: |:heavy_check_mark:|:heavy_check_mark:|  | 
| 2   | Nacho Cruz de la Haza | :heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:| | 
| 3   | Sergio Valenzuela Velasco | :heavy_check_mark: | :heavy_check_mark:|:heavy_check_mark: | | 
| 4   | Fernando González Ramos | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:| |
| 5   | Vidal	Perez Bohoyo  | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:| | 
| 6   | Iván	López Broceño | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:| |  
| 7   | John	Amachi Cielo  | :heavy_check_mark: |  | | | 
| 8   | Jhon Alejandro Delgado Lasprilla | :heavy_check_mark:  |  | | | 
| 9   | David Santiago Medina Altamirano |:heavy_check_mark: |  |:heavy_check_mark: | | 
| 10  | Adrián Cabello Garrido | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:| | 


## Material que debes traer

* **Un ordenador portátil**, con el Sistema operativo que normalmente uses: Linux, Mac ó Windows
* **Conexión a internet**: Tu portátil debe tener la conexión a internet operativa. La necesitaremos para descargar el software e instalarlo
* **Un cable USB-microUSB**: como el que se usa para conectar el móvil al ordenador. Es el que necesitas para conectar la placa a tu ordeandor y cargar los circuitos en la FPGA

## Instalación de Icestudio

[Icestudio](https://github.com/FPGAwars/icestudio) está en desarrollo, y evoluciondo muy rápido, por lo que la mayoría de la información que hay en internet ya está obsoleta :sweat_smile: :sweat_smile:

La **versión** que vamos a instalar es la **última**, que al día de hoy (miércoles 9-oct) es la **5.0-Nightly** (pero en breve tendremos una nueva :joy: :joy:)

* **Descargar** la última Nightly que hay en este enlace: [Icestudio-nightly](https://icestudio.io/#lk-download). Elige el ejecutable para tu sistema operativo y bájalo

* **Seguir las instrucciones** del [Tutorial 2: Poniendo en marcha Icestudio](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/V%C3%ADdeo-2:-%C2%A1Poniendo-en-marcha-Icestudio!). Pero teniendo en cuanta que... ¡en ese tutorial se usaba icestudio 0.3.1!! (Y ya vamos por el 0.5-nightly). Muchos pantallazos son diferentes. Sigue las instrucciones a partir del **Paso 2**

* Como cada uno tiene **su propio ordenador**, a cada uno le saldrán cosas diferentes :joy: :joy:. Yo estaré ahí para ayudaros uno a uno (Es lo bueno de los talleres presenciles)... pero... ¡tened paciencia!. No puedo estar con todos a la vez

## Instalaciones adicionales

* **Script communicator**. Terminal para comunicaciones serie. Instrucciones de instalación: [Tutorial 30: Puerto serie](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/V%C3%ADdeo-30:-Puerto-serie#instalaci%C3%B3n-del-scriptcommunicator)

* [Colección Jedi](https://github.com/FPGAwars/Collection-Jedi). Colección de componente para Icetudio. Instalaremos la **versión de Development**, que contiene lo último subido al github (Durante el taller seguramente habrá que actualizarla)

## Tests de validación

Antes de terminar la sesión 0 nos tenemos que asegurar de que **los siguientes puntos están funcionando**:

* Icestudio arranca (y tenemos controlado cómo arrancarlo)
* Que se descarga correctamente el circuito "Hola mundo": Colección **Default**: **Archivo/Ejemplos/1-Básico/01-Un LED**
* Colección Jedi correctamente instalada: Colocar un bit constante a 1: Const/Bits-1
* Podemos hacer copy&paste de los elementos en icestudio (probar con el bloque Bit-1)
* Puerto serie funciona correctamente: 
    * Cargar circuito de ejemplo de la colección Jedi: Ejemplos/Test/02-Serial-eco de la colección Jedi
    * Abrir script comunicator, a 115200 baudios

## Recursos

### Para iniciarse
* [Tutorial de Electrónica Digital para makers con FPGAs Libres](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki) (**¡¡Empieza por aquí!!** :smiley:)
* [FPGAwars](http://fpgawars.github.io/): Página principal
* [Grupo de FPGAwars](https://groups.google.com/forum/#!forum/fpga-wars-explorando-el-lado-libre). Grupo de Google donde se habla sobre FPGAs Libres

### Nivel medio

* [Cuadernos técnicos sobre FPGAs Libres](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki)

### Icestudio

* [Repositorio de Icestudio en Github](https://github.com/FPGAwars/icestudio)
* [Icestudio, Nightly-builds](https://icestudio.io/)
* [Índice de recursos para Icestudio](https://github.com/FPGAwars/icestudio-blocks/wiki)

### VideoBlogs

* [VideoBlogs: Píldoras de conocimiento](https://github.com/Obijuan/videoblog/wiki). Colección de vídeos de diversos temas. Hay muchos sobre el ecosistema de las FPGAs libres y las cosas que van apareciendo

## Notas sobre el taller

* (Notas tomadas durante el taller: bugs, problemas, faqs, etc...)

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Créditos y agradecimientos

* [Carlos Venegas](https://github.com/cavearr). Ha implementando las nuevas mejoras de icestudio 0.5: edición de módulos, etiquetas y cantidad de errores corregidos. ¡Muchas gracias!
* [Jesús Arroyo](https://github.com/Jesus89). Creador de Icestudio. Gracias a esta herramienta podemos acercar la electrónica digital práctica a mucha más gente. ¡Muchas gracias!
* [Clifford Wolf](http://www.clifford.at/) y la comunidad de **FPGAs libres**: Gracias a ellos disponemos de herramientas libres para adaptarlas a nuestros propósitos. Muchísimas gracias

# Enlaces

* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Portada/logos-urjc-gsyc-peloto.png)


