# SENSORTAG
Antes de realizar el build de la app del Sensortag, es necesario comprobar la ruta de los archivos de cabecera de Contiki en el archivo make de la app. Sino se ha modificado el árbol de archivos que se presenta en el repositorio no debería haber ningún problema de compilación (en versiones posteriores el repositorio será stand-alone por lo que actualmente es necesario comprobar la ruta), en caso contrario se debe modificar la línea siguiente en el archivo "make":  
`CONTIKI = ../../..`  
Añadiendo o quitando `../` como sea neceario para llegar al archivo raíz del proyecto (carpeta raíz de Contiki).  
Una vez modificado se debe abrir una nueva ventana de terminal con la ruta de la carpeta *Very Sleepy Demo* e introducir la siguiente orden:    
`make very-sleepy-demo TARGET=srf06-cc26xx BOARD=sensortag/cc2650 CPU_FAMILY=cc26xx`  
En la mayoría de dispositivos compatibles con Contiki basta con ejecutar el argumento TARGET junto con make, pero Sensortag (cc2650) pertenece a una familia de dispositivos con ligeras diferencias que pueden ser importantes en algunos proyectos.  
Al finalizar la compilación, se creará un archivo .hex que será el nuevo firmware del Sensortag.  

#GATEWAY 802.15.4/SLIP WEPTECH
Para realizar el build del firmware del gateway es necesario utilizar la copia de Contiki que contiene este proyecto (se añadirá en unos días) ya que Contiki por defecto no da soporte a la plataforma *cc2538-cc1200-eth*. En caso de no querer hacer uso de esta copia de Contiki se debe copiar la carpeta *cc2538-cc1200-eth* del directorio */contiki/platform/* 
El software original de esta plataforma y las instrucciones para modificar la versión de contiki pueden ser descargadas [desde la página web del fabricante] (URL "https://www.weptech.de/6LoWPAN_IoT_Gateway_EN.html").  
Al igual que con el archivo *make* del Sensortag, si se ha modificado la ruta a los archivos será necesario modificar la línea `Contiki = ../../../..` para hacerla coincidir con la raíz del sistema de directorios del repositorio.  
Una vez modificado el archivo make se debe abrir una ventana de terminal con la ruta de la carpeta *border-router* e introducir la siguiente orden:  
`make border-router TARGET=cc2538-c1200-eth`  
Esta vez el firmware del dispositivo será modificado con el archivo .bin resultante de la operación anterior.

