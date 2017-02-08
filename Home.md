#INICIO
Desde esta wiki se pretende explicar todos los pasos a seguir para desarrollar y hacer funcionar correctamente una aplicación para Sensortag 2.0 con una función muy básica (apagar o encender un LED) pero que tiene funcionalidades muy interesantes como; el soporte Coap Multicast (para enviar órdenes a varios nodos a la vez), la actualización del software por radio (OTA) o el desarrollo del modo de bajo consumo.  
Este proyecto no aporta nada nuevo si tomamos cada una de las partes por separado. Sin embargo si se unen todas ellas se obtiene una aplicación fácilmente modificable y con funcionalidades muy interesantes en el desarrollo de IoT y centrada en disminuir el consumo hasta el más bajo nivel posible para obtener una vida mínima de funcionamiento de 10000h en la aplicación mostrada en este repositorio.  
Como ya se ha dicho este proyecto es la suma o unión de otros así contiene partes de los siguientes:  
+ [Contiki Project] (URL "https://github.com/contiki-os/contiki")
+ [Mark Solters/contiki] (URL "https://github.com/msolters/contiki")  
+ [Mark Solters/ota-server] (URL "https://github.com/msolters/ota-server")  

Además se ha hecho del add-on de firefox [Copper](URL "https://addons.mozilla.org/en-US/firefox/addon/copper-270430/") para gestionar los recursos Coap desde el propio PC cliente.  
Aunque está wiki se está haciendo para evitar la tediosa búsqueda de información a través de la web y github, si no queda algo claro estos repositorios contiene información adicional de gran ayuda.

