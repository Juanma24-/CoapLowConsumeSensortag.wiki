En esta sección se describe el método para hacer debug al sensortag usando el serial port y el Devpack usado anteriormente para cargar el firmware en el mismo Sensortag.  
Se hace uso de la herramienta de Contiki *serialdump* ejecutando el siguiente código:
```  
cd /tools/sky
sudo ./serialdump-linux -b115200 /dev/ttyS0
```  
Es posible que el puerto serie usado por el dispositivo no sea el S0. Para saber que puertos están en se ejecuta el siguiente comando:  
`dmesg | grep tty`

Es sólo cuestión de probar cuál es el correcto en cada ocasión...

