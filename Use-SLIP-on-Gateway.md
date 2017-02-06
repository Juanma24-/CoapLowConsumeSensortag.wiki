Para usar el gateway es necesario "forzar" la dirección introduciendo un prefijo ipv6 para crear dicha dirección. Se consigue mediante la herramienta (incluida en Contiki) *Tunslip6*. Las órdenes a ejecutar son las siguientes:
```  
cd /tools/  
sudo tunslip6 aaaa::1/64  
```  
Esta orden forzará el prefijo y se podrá obtener la información del gateway mediante navegador web.  
Para obtener los datos de debug del gateway se debe conectar mediante puerto serie con el PC usando *putty*. Es muy importante arrancar putty en root para evitar problemas de permisos. Los parámetros son los siguientes:  
* Serial   
En pestaña Serial   
* /dev/ttyUSB0   
* Baud Rate = 115200    
* Data Bits = 8  
* Stop Bits = 1  
* Parity = None 
* Flow Control = None  

