
### Configuración desde CERO

Necesaria realizar, luego de un [[RESET|indic_reset_reboot]] o por ser nuevo el MIFI UNE.  


***
> 
* Ésta sección pertenece al [[proyecto wiki|home]], donde encuentra [[más indicaciones|indic_00_indicaciones]] para configurar el [[MIFI UNE|guia_mifi_hardware]].  
* Si al leer y/o seguir las indicaciones, encuentra que no le sirven... por favor indique más detalles de su duda a la [comunidad](https://plus.google.com/communities/102160231354826702777).



***

> IMPORTANTE: Recomendación, saque la SIM para evitar consumo de datos (por celular) no deseados.  
Instrucciones en las [[partes internas|guia_mifi_hardware#partes-internas]].

 

:black_large_square: -- Conectarse a la red WIFI generada por el MIFI UNE.  
NOTA: Revise la sección: [[Claves de referencia|indic_referencias]]  


:black_large_square:  -- Conectarse a la dirección para configurar el MIFI UNE.  
Siga las instrucciones en la sección: [[Conexión de administrador para configuración|indic_conex_admin]]  
Si la conexión es exitosa se abre automáticamente la página para configuración rápida u otra con la información de estado.


:black_large_square: -- http://192.168.0.1/device/lang.htm  
Cambio a idioma inglés.  
> 
En todas las indicaciones se han usado los nombres de **menús en inglés**.  
Opino que es más conciso y directo que el español en materia de indicaciones técnicas. --[[Gust AF|proy_colaboradores#gust-af]]  


:black_large_square: -- http://192.168.0.1/device/pwr_manag.htm  
Cambia los tiempos para que el MIFI UNE entre en modo de ahorro de energía.  
_Suspend_: Cantidad de tiempo para suspender el MIFI UNE.  
_Deep Sleep_: Cantidad de tiempo para hibernar el MIFI UNE.

El modo se activa cuando no hay equipos conectados a la WIFI del MIFI UNE.  
> NOTA: para reactivar el MIFI UNE basta con presionar el botón de encendido.



:black_large_square: -- http://192.168.0.1/device/sys_manag.htm  
CAMBIO contraseña (password) para el usuario administrador del MIFI UNE.  
OPCIONAL cambio usuario (username).  



:black_large_square: -- http://192.168.0.1/wifi/ssid1.htm  
Cambie los valores necesarios (para nombre y clave de la WIFI) y al final presione el botón APPLY.  
Espere un momento y vuelva a conectarse a la nueva WIFI.


**Wi-Fi Settings**

_Network Name (SSID)_  
CAMBIO por un nombre de WIFI más amigable.

_Channel_  
Generalmente se deja en AUTO.

_Broadcast Network Name (SSID)_  
Generalmente se deja la marca.  
Se quita la marca si no quiere que su WIFI ande “gritando” (Broadcast) su nombre.


**Wi-Fi Security**

_Security Mode_  
Generalmente se utiliza WPA2-PSK(AES).

_Security Key_  
CAMBIO con WPA2-PSK(AES) por una clave de 11 caracteres, entre letras y números.



:black_large_square: -- http://192.168.0.1/network/lan_setup.htm  
CAMBIO dirección IP para red WIFI generada por el MIFI UNE.  

Cambie los valores necesarios y al final presione el botón APPLY.  
Espere un momento y vuelva a conectarse usando la nueva dirección IP.  
> NOTA: Si tiene problemas para volver a conectarse con la dirección de configuración; conecte a otra WIFI y luego a la del MIFI UNE. O apague y encienda la WIFI y verifique que se conecta a la red WIFI generada por el MIFI UNE.


**Network Setup - Local IP Address**  
CAMBIE la dirección IP a una por ejemplo: 192.168.**11.1**  
> Mantener el número 192.168, ya que así la identifica como una red en el rango de IP privadas.  
Tal como explican acá: http://es.wikipedia.org/wiki/Red_privada


**DHCP Setup**  
Juegue con estos rangos si sabe lo que hace, si no sabe... ni los vea!  
Ejemplo valores predeterminados.  
`DHCP Server: Enabled`  
`Number of Address: 64`  



***

#### Conexión a red celular  
Siga las instrucciones en sección: [[Uso del MIFI UNE conectado a red de datos celular|indic_red_celular]]  

Luego si lo necesita, siga las instrucciones en sección: [[Uso SIM prepago|indic_sim_prepago]]


#### Conexión a WIFI casa  
Siga las instrucciones en sección: [[Uso del MIFI UNE como puente hacía la WIFI de la casa o trabajo|indic_puente_wifi]]  