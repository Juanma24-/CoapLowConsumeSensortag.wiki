## Build
Antes de realizar el build de la app del Sensortag, es necesario comprobar la ruta de los archivos de cabecera
de Contiki en el archivo make de la app. Sino se ha modificado el árbol de archivos que se presenta en el repositorio
 no debería haber ningún problema de compilación (en versiones posteriores el repositorio será stand-alone por lo que
 actualmente es necesario comprobar la ruta), en caso contrario se debe modificar la línea siguiente en el archivo "make":  
`CONTIKI = ../../..`  
Añadiendo o quitando `../` como sea neceario para llegar al archivo raíz del proyecto (carpeta raíz de Contiki).
Una vez modificado se debe abrir una nueva ventana de terminal con la ruta de la carpeta *Very Sleepy Demo* e introducir la siguiente orden:  
`make very-sleepy-demo TARGET=srf06-cc26xx BOARD=sensortag/cc2650 CPU_FAMILY=cc26xx`  
En la mayoría de dispositivos compatibles con Contiki basta con ejecutar el argumento TARGET junto
con make, pero Sensortag (cc2650) pertenece a una familia de dispositivos con ligeras diferencias que pueden
ser importantes en algunos proyectos.  
Al finalizar la compilación, se creará un archivo .hex que será el nuevo firmware del Sensortag.
***

## Upload Firmware
Para cargar el firmware se hará uso del software [*Uniflash*](URL "http://processors.wiki.ti.com/index.php/Category:CCS_UniFlash") de Texas Instruments(R).
Una vez abierto y seleccionado el dispositivo y el debugger de nuestro Sensortag (*cc2650, [XDS110 USB Debug Probe](URL "http://processors.wiki.ti.com/index.php/Debug_DevPack_User_Guide")*), se accede a la pantalla de configuración. A continuación se sigue el siguiente proceso:  

1. Se selecciona la pestaña *Settings & Uttilities*. Se procede a borrar el firmware anterior pulsando sobre el botón *Erase Entire Flash*.
2. **OPCIONAL** Se recomienda comprobar el correcto borrado de la memoria. Para ello una vez borrada se accede a la pestaña *Memory* dónde todas las direcciones de memoria deberían estar completadas con FFFFFF (todo los bits a 1).
3. Se procede a cargar el nuevo firmware. En la pestaña *Program* se pulsa sobre el el botón *Browse* (también se puede pulsar sobre el cuadro de dirección) y se selecciona el archivo .hex con el firmware deseado (en este caso el archivo very-sleepy-demo.hex). Sólo queda ya pulsar sobre el botón *Load Image* y esperar a que termine el proceso.
***

## Debugging Sensortag
En esta sección se describe el método para debugear el Sensortag usando el serial port y el Devpack usado anteriormente para cargar el firmware en el mismo Sensortag. Se hace uso de la herramienta de Contiki *Serialdump* ejecutando el siguiente código:
```
cd /tools/sky
sudo ./serialdump-linux -b115200 /dev/ttyACM0
```
Los parámetros necesarios para el uso del programa son dos:
* *Baud Rate*: El sensortag tiene un baud rate de 115200 para debug. Este parámetro puede ser modificado desde el archvio *contiki-cong.h* de
la plataforma aunque no se recomienda su modificación.
* *Puerto Serie*: El puerto por el cuál se debe escuchar. Es posible que el puerto serie usado por el dispositivo no sea el S0.
Para saber que puertos están en se ejecuta el siguiente comando:
`dmesg | grep tty`. Es sólo cuestión de probar cuál es el correcto en cada ocasión, pero por experiencia propia suele ser el puerto serie (ACM0,ACM1,ACM2,...)
de valor más bajo en activo.
