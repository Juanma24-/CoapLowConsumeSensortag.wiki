#SENSORTAG
Para cargar el firmware se hará uso del software *Uniflash* de Texas Instruments(R). Una vez abierto y seleccionado el dispositivo y el debugger de nuestro Sensortag (*cc2650, XDS110 USB Debug Probe*), se accede a la pantalla de configuración.  

1. Se selecciona la pestaña *Settings & Uttilities*. Se procede a borrar el firmware anterior pulsando sobre el botón *Erase Entire Flash*.  
2. OPCIONAL Se recomienda comprobar el correcto borrado de la memoria. Para ello una vez borrada se accede a la pestaña *Memory* dónde todas las direcciones de memoria deberían estar completadas con FFFFFF (todo los bits a 1).  
3. Se procede a cargar el nuevo firmware. En la pestaña *Program* se pulsa sobre el el botón *Browse* (también se puede pulsar sobre el cuadro de dirección) y se selecciona el archivo .hex de la carpeta very-sleepy-demo. Sólo queda ya pulsar sobre el botón *Load Image* y esperar a que termine el proceso.  

***
# GATEWAY 802.15.4/SLIP WEPTECH  
Para cargar el nuevo firmware en el gateway es necesario utilizar una de las herramientas de las que dispone contiki llamada *cc2538-bsl*. Así seguimos los siguientes pasos para configurar el gateway:  
1. Conectar el gateway mediante USB al PC y entrar en modo *Bootloader*. Se consigue pulsando el botón de selección del Gateway mientras se hace un reset.
2.Se abre una nueva ventana de terminal con la siguiente ruta (dentro del directorio raíz del proyecto) y se ejecuta la orden:  
`cd /tools/cc2538-bsl`  
`python cc2538-bsl.py -e -w -v -b 460800 -p /dev/ttyUSB0 /path/to/file.bin`  
Sustituyendo `/path/to/file.bin` por la ruta hasta el archivo .bin generado anteriormente. Se recomienda copiar el .bin al directorio de cc2538-bsl para facilitar y reducir el código de la línea (menos trabajo). 
