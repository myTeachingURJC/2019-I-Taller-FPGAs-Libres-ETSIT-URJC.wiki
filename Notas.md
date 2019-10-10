### Dar permisos de acceso al puerto serie en Linux

El usuario debe pertenecer al grupo dialout

```
sudo adduser $USER dialout
```

### Instalación de la appimage de icestudio en el menú lateral

* Clonar o bajarse el repo del curso
* Ir al directorio wiki/Sesion-0/download
* Copiar a ese directorio el fichero .appimage: icestudio-0.5.0-dev-linux64.AppImage
* Dar permisos de ejecución al script (icestudio_installer.sh)
* Ejecutar el script:

```
$ ./icestudio_installer.sh 
This script installs Icestudio as a user application
----------------------------------------------------

Icestudio.desktop installed!
Icestudio project registered!
```
* Icestudio debería parecer ahora en el menú de Actividades
* Con el botón derecho lo incluimos como favority (y aparece en la barra)
