
### Uso del MIFI UNE como puente hacía la WIFI de la casa o trabajo

El objetivo es usar la capacidad y velocidad de la red WIFI de la casa, trabajo, etc.  
> No es necesario estar conectado a una red de datos celular (3G o 4G), tener cobertura o una SIM insertada.

Escenarios de ejemplo:  
> 
Quiere que algunos visitantes puedan conectarse a la WIFI de la casa, pero sin que conozcan la contraseña del router de la casa.  
> 
Visita otra ciudad (donde Juaco) y quiere conectar su laptop, dos tablets y el smartphone a la red WIFI de Juaco. Entonces utiliza el MIFI UNE para hacer el puente a la red de Juaco y así no escribe la misma configuración 4 veces. Con la salvedad que ya había configurado todos sus equipos con la WIFI que genera el MIFI UNE.



VERIFICACIÓN SIGUIENTES CONFIGURACIONES:

:black_large_square: -- http://192.168.11.1/network/wl_setting.htm  
Activación del modo HOTSPOT WIFI.

**Wi-Fi Mode Settings**  
Uso en modo: SSID1 & Wi-Fi.

**WLAN** en modo: ON.  
Uso modo ON para activar la red WIFI generada por el MIFI UNE.  
Uso modo OFF para desactivar la red WIFI, pero puede conectarse al MIFI UNE usando el puerto USB.


:black_large_square: -- http://192.168.11.1/network/wl_profile.htm  
Conexión a la WIFI de la casa o trabajo.

**Profile Management**  
Compruebe que aparezca el nombre de la WIFI de la casa, trabajo, etc.  

Si no aparece, tiene posibilidad de establecer una nueva conexión.
> 
http://192.168.11.1/network/wl_scan.htm  
**AP List**, muestra una lista de los puntos de acceso (WIFI) cercanos.  
Seleccione su WIFI en el icono debajo de la columna CONFIGURE.  
Escriba su clave (Security Key) para la WIFI, espere un momento y ya tendrá Internet.


:black_large_square: -- http://192.168.11.1/status/info.htm  
Revisión de información de estado.

**WAN Wi-Fi Connection**

_Connection Status_  
Estado de conexión a la WIFI de la casa, trabajo, etc.

_Network Name(SSID)_  
Nombre de la WIFI a la que esta conectado el MIFI UNE.

_IP Address/Subnet Mask, Gateway, Primary DNS, Secondary DNS_  
Direcciones IP asignadas.


**Wi-Fi Connection**

_Status_  
Estado de WIFI generada en el MIFI UNE.

_Client Count_  
Número de equipos conectados a la WIFI del MIFI UNE.


:white_large_square: -- A partir de éste momento los equipos (computador, tablet, smartphone, nevera, etc) que conecte al MIFI UNE tienen la posibilidad de acceso a Internet.

