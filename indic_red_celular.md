### Uso del MIFI UNE conectado a red de datos celular

Tipo de uso básico para el cual se ha invertido en la compra del equipo.


VERIFICACIÓN SIGUIENTES CONFIGURACIONES:


:black_large_square: -- http://192.168.11.1/network/wl_setting.htm  
Escoja el modo de uso.  
Al activarlo el MIFI UNE se reinicia, espere un momento y vuelva a conectarse a la WIFI del MIFI UNE.

**Wi-Fi Mode Settings**

_Single Mode_  
Necesita que otros equipos tengan Internet al utilizar sólo la red de datos por celular (3G o 4G LTE).

_SSID1 & SSID2_  
FALTA TEST

_SSID1 & Wi-Fi_  
RECOMENDADO. Necesita que otros equipos tengan Internet al utilizar la red de datos por celular (3G o 4G LTE) o por la WIFI de la casa o trabajo, si está disponible.

**WLAN** en modo: ON.  
Uso modo ON para activar la red WIFI generada por el MIFI UNE.  
Uso modo OFF para desactivar la red WIFI, pero puede conectarse al MIFI UNE usando el puerto USB.



:black_large_square: -- http://192.168.11.1/network/lte_setup.htm  
Cambio configuración para red celular.

**Auto Connect**  
Recomiendo: quite la marca, si usa plan de datos PREPAGO.  
Deje marcada si necesita tener conectado la red de datos por celular al encender el MIFI UNE.

**Roaming**  
Recomiendo: quite la marca.  
Deje marcada si necesita uso de roaming internacional.

**Network Mode**  
Recomiendo: deje en AUTO.  
O seleccione 3G/2G o 4G si alguno de estas es su preferida.

**APN**  
Nota: Sólo he realizado test para Tigo y Claro (Comcel). --[[Gust AF|proy_colaboradores#gust-af]]  
> Ejemplo con los parámetros del APN para otros operadoradores se encuentran en varias páginas web, por ejemplo esta: 
https://www.colombiandroid.com/general/guia-para-configurar-apn-de-operadores-colombianos-tigo-claro-y-movistar/ 

> PARA TIGO:  
Recomiendo: dejar en SELECTION.  

> PARA CLARO:  
Manual: internet.comcel.com.co  
Username: comcel  
Password: comcel  
Re-Enter to Confirm: comcel  
Method: NONE  


:black_large_square: -- INSERTE una micro SIM  
De cualquier operador para conectarse con datos 3G o una de CLARO para datos 4G LTE.


:black_large_square: -- Verifica SIM activa o con saldo.  
Se pueden realizar estos procesos y otros más, usando mensajes de texto (SMS) y códigos USSD.

Escriba nuevos mensajes de texto (SMS) y revise o borre los anteriores.  
http://192.168.11.1/app/sms_compose.htm  
http://192.168.11.1/app/sms_inbox.htm


http://192.168.11.1/app/ussd.htm  
> Por ejemplo con Tigo:  
 \*10# Consulta Saldo Prepago.  
 \*111# Compra de paquetes Internet y otros.

> Por ejemplo con Claro:  
 \*103# Consulta Saldo Prepago.  
 \*611# Compra de paquetes Internet y otros.


:black_large_square: -- http://192.168.11.1/app/statistics_setup.htm  
Posibles cambios que afectan el registro de estadísticas de consumo para datos celular.

_Monthly Statistic Starts From_  
_Weekly Statistic Starts From_   
Día del mes y semana en que empieza a contar el plan de datos celular.

**QUOTA**  
Limite de datos del plan, escribirlo como mega bytes por mes.  
> NOTA: así el plan sea “ilimitado”, el operador aplica algo llamado “uso razonable” u otro nombre similar... lo que a fin de cuentas es un límite.

**RESET**  
Afecta las estadísticas de uso de datos por celular, colocándolas en cero.  
> Las cuales pueden ser vistas acá:  
http://192.168.11.1/app/statistics.htm


:black_large_square: -- http://192.168.11.1/status/info.htm  
Información de estado.

**LTE Connection**  
Connection Status: Connected  
El botón CONNECT es la forma manual para conectar / desconectar los datos por celular. Ya sea para ahorro de batería o dinero en el plan de datos.

> Recuerde para tener una conexión automática, cada vez que encienda el MIFI UNE, se coloca la marca en **Auto Connect** y clic en el botón APPLY, en: http://192.168.11.1/network/lte_setup.htm


:white_large_square: -- A partir de éste momento los equipos (computador, tablet, smartphone, nevera, etc) que conecte al MIFI UNE tienen la posibilidad de acceso a Internet.

> NOTA: Recuerde que por tratarse de una conexión por celular ésta puede ser lenta y si se dedica a ver vídeos en alta resolución, su cantidad de datos disponibles para navegación se van a ver seriamente disminuidos.


:white_large_square: -- Si posee dispositivos Android tiene la posibilidad de marcar el equipo MIFI UNE como un punto de acceso con datos celular (MOBILE HOTSPOT)  
Ésto da la posibilidad de recibir una advertencia si intenta descargar una gran cantidad de datos mientras se encuentra conectado por 3G o 4G.

> Detalles de donde se encuentra "escondida" ésta opción en Android:  
How to tag Wifi access points as mobile hotspots on your Android device  
By Alex Dobie | Jan 29 2013  
http://www.androidcentral.com/how-tag-wifi-access-points-hotspots-your-android-device

> 
Android 4 le llama: Mobile Hotspots.  
Android 5 le llama: Metered WIFI networks.  

