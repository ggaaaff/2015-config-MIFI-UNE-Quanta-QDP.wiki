
### Uso micro SIM prepago

Importante revisar esta lista de chequeo cuando necesite activar un plan Internet prepago.  

> Ésta guía requiere menos destrezas tecnológicas que la configuración inicial.   
_Utilizados nombres de menús en inglés y español._ 

Los pasos son generales y aplican a cualquier operador.  
> En algunos ejemplos se utilizan referencias a Tigo, ya que es la micro SIM que he tenido disponible para realizar las pruebas. --[[Gust AF|proy_colaboradores#gust-af]] 

NOTA: Al final de la página encuentra códigos USSD para cada operador.



***

VERIFICACIÓN SIGUIENTES CONFIGURACIONES:  

:black_large_square: -- Cerciorarse que el equipo MIFI UNE este bien configurado:  

* Preguntándole a quien le ayudó con la configuración.  
* O bien realizándola por su cuenta, según [[las indicaciones|indic_00_indicaciones]] recomendadas en ésta wiki. 



:black_large_square: -- http://192.168.11.1/status/info.htm  
Desconexión de la red celular.

**LTE Connection**  
_Connection Status_  
Asegurarse que se encuentre desconectado (**Disconnected**).  
> Más tarde se procede a la conexión, esto para evitar gasto de dinero o carga del plan.  


:black_large_square: -- http://192.168.11.1/app/statistics_setup.htm  
Información importante de estadísticas por consumo de datos. 

**Quota**  
Active el límite del plan de datos que va a comprar, escribirlo en Mega Bytes.  
> En teoría al pasar el límite de datos, el MIFI UNE se desconecta de la red celular.  
De ésta manera no se desperdicia dinero por haber sobrepasado la capacidad.  


**Reset**  
Afecta las estadísticas de uso de datos por celular, colocándolas en cero.  
> Las cuales pueden ser vistas acá:  
http://192.168.11.1/app/statistics.htm



:black_large_square: -- Cerciorarse que el MIFI UNE tenga insertada una **micro SIM prepago**.


:black_large_square: -- Verifica micro SIM activa y saldo.

http://192.168.11.1/app/ussd.htm  
Para consulta de saldo Tigo, escriba el código: *10#  
Luego clic en botón SEND y espere unos segundos por la respuesta.   


:black_large_square: -- Compra/ Activación paquetes Internet prepago.  
Tiene dos formas de realizarlo, usando mensajes de texto (SMS) o códigos USSD.


:white_small_square: http://192.168.11.1/app/ussd.htm  
Para consultar y comprar el plan Tigo que más le convenga escriba el código: *111#  
Luego clic en botón SEND y espere unos segundos por la respuesta.   
Luego siga las instrucciones del menú en pantalla para compra de paquetes Internet.  
> Ejemplo del menú principal en fecha (2015/05/02):  
1.Paq Dia 2.Paq Semana 3.Paq Mes 4.ExtraSaldo 5.Minutos,Internet y Mas  
6.Favoritos 7.Promociones 8.MiCuenta 9.Servicios  


:white_small_square: http://192.168.11.1/app/sms_compose.htm  
También puede escribir mensajes de texto (SMS).  
> Utilice la siguiente dirección para leer todos los SMS que reciba.  
http://192.168.11.1/app/sms_inbox.htm  

Ejemplos de paquetes Internet prepago Tigo a la fecha (2015/05/02):  
> * Internet Total Hora o 40MB  ($999)  
SMS gratuito con la palabra HORA al 201.  
http://www.tigo.com.co/node/16711  

> * Internet Total Día 200 MB ($3.700)  
SMS gratuito con la palabra DIA al 201.  
http://www.tigo.com.co/node/16708  
Hasta las 11:59pm del **tercer día** a partir de la fecha y confirmación de la activación o hasta que se consuman los recursos. 

> * Internet Total Quincenal o (1GB) 1024MB ($24.900)  
SMS gratuito con la palabra TOTAL15 al 409.  
http://www.tigo.com.co/node/17668



:black_large_square: -- http://192.168.11.1/network/lte_setup.htm  
Configuración de la auto conexión a la red celular.  

**Auto Connect**  
Quitar o dejar la marca, depende de la cantidad de tiempo o datos (es decir dinero) que cargue en su plan de datos PREPAGO.  

* Quite la marca, si carga para un par de horas.  
* Dejar marcado, si carga para mínimo un día.  

> IMPORTANTE: **AL FINALIZAR el saldo del plan prepago, recomiendo: quitar la marca.** 


:black_large_square: -- http://192.168.11.1/status/info.htm  
Conexión de la red celular.

**LTE Connection**  
_Connection Status_  
Cuando vaya a utiliza la red celular asegurarse que se encuentre conectado (**Connected**).  
Puede ser necesario hacer clic en el botón CONNECTED.  
> Si no necesita la red celular por un tiempo, asegurarse de desconectarlo (**Disconnected**) 




***

A continuación un resumen de códigos USSD y enlaces a webs con información de planes Internet prepago.  
> Puedes ayudar a ampliar ésta sección.  
Comparte los detalles en un mensaje a la [[comunidad wiki|https://plus.google.com/communities/102160231354826702777]].  


#### Códigos USSD por operador

**Tigo**  
\*10# Consulta [[Saldo Prepago|http://conoce.tigo.co/knowledgebase/articles/259255]].  
\*111# [[Compra|http://conoce.tigo.co/knowledgebase/articles/259259]] de paquetes Internet y otros.


**Claro**  
\*103# Consulta [[Saldo Prepago|http://www.claro.com.co/wps/portal/co/pc/personas/movil/prepago/planesytarifas/cons-saldo#01-cons saldo]].  
\*611# Compra de paquetes Internet y otros.




#### Planes Internet prepago


**Tigo**  
http://www.tigo.com.co/personas/planes/internet-prepago

> Planes con paquetes **Internet Total** y suscripciones:  
http://www.tigo.com.co/personas/planes/internet-prepago/internet_en_tu_telefono  
http://www.tigo.com.co/personas/diainternet-Tigo  

>> Sólo queda advertir que la gran cantidad de opciones en Tigo, hace casi inmanejable la selección.  



**Claro**  
http://www.claro.com.co/wps/portal/co/pc/personas/internet/internet-movil#03-Prepago



#### Cobertura señal  

**Tigo**  
http://www.tigo.com.co/mundo-tigo/cobertura  
http://www.tigo.com.co/mundo-tigo/cobertura/cobertura-4g  

**Claro**  
http://www.claro.com.co/portal/co/pc/personas/ayuda/mapa-cobertura-movil/  