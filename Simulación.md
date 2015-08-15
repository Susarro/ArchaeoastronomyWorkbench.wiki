Hemos implementado los algoritmos de Meeus[1] para obtener las coordenadas ecuatoriales y horizontales del Sol, la Luna, los planetas visibles a simple vista (Mercurio, Venus, Marte, Júpiter y Saturno) o las estrellas incluidas en el catálogo. A partir de ellas ofrecemos las siguientes opciones.

# 1.- Fenómeno estelar

Permite determinar las fechas de orto u ocaso heliaco u acrónico para una estrella del catálogo según el procedimiento descrito en el artículo [El estudio de los fenómenos estelares en los santuarios prehistóricos](http://asturiense.blogspot.com.es/2015/02/el-estudio-de-los-fenomenos-estelares.html)[2]. 

Al seleccionar esta opción aparecerán varios cuadros de diálogo que requieren introducir las coordenadas del punto de observación, el año, el acimut de la dirección considerada y la estrella. Se ejecuta entonces un algoritmo que recorre el año especificado y calcula el brillo del cielo en el momento en el que la estrella alcanza diariamente el acimut indicado. Finalmente se muestra una gráfica que muestra la evolución temporal del brillo del cielo y el brillo de la estrella cuya intersección señala el acontecimiento de los fenómenos heliaco o acrónico. También se muestran barras verticales que señalan el acontecimiento de los solsticios, equinoccios y fiestas de media estación. 


# 2.- Evolución temporal variables astros

Permite obtener una gráfica con la evolución temporal de las coordenadas ecuatoriales y horizontales del Sol, la Luna, los planetas visibles a simple vista (Mercurio, Venus, Marte, Júpiter y Saturno) o las estrellas incluidas en el catálogo. 

Al seleccionar esta opción aparecerá un cuadro de diálogo que requiere introducir las coordenadas del punto de observación y otro que permite seleccionar las coordenadas a graficar. Este cuadro de diálogo muestra dos listas: la de la izquierda muestra las variables disponibles y la de la derecha las variables seleccionadas que serán graficadas. 

El texto de cada variable incluye el nombre del astro al que se refiere y, después de una coma, el tipo de la coordenada. DE es declinación, AR es ascensión recta, A es acimut y h es elevación.

El campo **Filtro**, cuando tiene contenido, permite mostrar en la lista de las variables disponibles solo aquellas cuyas descripción contiene el texto introducido. Por ejemplo, si introducimos el texto Sol en **Filtro**, solo veremos las variables Sol, DE, Sol, AR, Sol, A y Sol, h. Si el campo **Filtro** está vacío, se muestran todas las variables disponibles.

El botón **>** copia las variables seleccionadas de la lista de variables disponibles en la lista final; El botón **<** elimina las variables deseadas de la lista final; El botón **>>** copia todas las variables disponibles en la lista final.

Al pulsar el botón **Aceptar** aparecerá un cuadro de diálogo que requiere introducir la fecha inicial, la fecha final y el paso en días. Este paso puede ser decimal, de modo que si se desea un incremento de paso de, por ejemplo, 1 hora, debemos introducir el valor de 0.0417 (obtenido al dividir 1 día entre 24 horas). 

Al aceptar aparecerá una gráfica con la evolución temporal de las coordenadas especificadas desde la fecha inicial hasta la fecha final especificadas y con el paso determinado.

# 3.- Luna

Permite determinar dos tipos de objetivos astronómicos lunisolares: (a) La fecha en la que se produce la primera aparición u ocultación de la Luna a partir del acontecimiento de un solsticio, equinoccio o fiesta de media estación. (b) La fecha en la que se produce la coincidencia de acimutes en la salida del Sol y la Luna llena, denominado "equinoccio megalítico" [4].

## Primera Luna

Esta opción permite graficar la fase, acimut y elevación de la Luna en el momento en el que se produce su primera aparición en el cielo atendiendo al procedimiento descrito en el artículo [3] a partir de un acontecimiento solar determinado: Solsticio, equinoccio o fiesta de media estación.

Al seleccionar esta opción aparecerán cuadros de diálogo que requieren introducir las coordenadas del punto de observación, del año inicial, el número de años y el acontecimiento solar a partir del cual se determina el acontecimiento de la primera luna. 

## Última Luna

Esta opción permite graficar la fase, acimut y elevación de la Luna en el momento en el que se produce su primera ocultación en el cielo atendiendo al procedimiento descrito en el artículo [3] a partir de un acontecimiento solar determinado: Solsticio, equinoccio o fiesta de media estación.

Al seleccionar esta opción aparecerán cuadros de diálogo que requieren introducir las coordenadas del punto de observación, del año inicial, el número de años y el acontecimiento solar a partir del cual se determina el acontecimiento de la última luna.

## Equinoccio megalítico

Esta opción permite graficar los acimutes del Sol y la Luna cuando se produce su cruce atendiendo al procedimiento descrito en [4].

Al seleccionar esta opción aparecerán cuadros de diálogo que requieren introducir las coordenadas del punto de observación, del año inicial, el número de años y el acontecimiento solar a partir del cual se determina el acontecimiento del fenómeno.

# 3.- Coincidencia en elevación planeta-estrella

Permite obtener los acimutes y declinaciones de la conjunción entre un planeta considerando este como el momento de coincidencia de elevaciones de ambos durante su salida o puesta. Está especialmente orientado a resolver la coincidencia en elevación entre Saturno y Aldebarán [5].

Al seleccionar esta opción aparecerán cuadros de diálogo que requieren introducir las coordenadas del punto de observación, el intervalo temporal, la estrella, el planeta y si la coincidencia se busca en la salida o en la puesta. 

# 4.- Calendario

Permite obtener las fechas en las que acontecen los hitos del ciclo solar: solsticios, equinoccios y fiestas de media estación para el año especificado. Para su cálculo se ha seguido el procedimiento detallado en el artículo [6].

# Referencias
[1] MEEUS, J., Astronomical algorithms, Willmann-Bell, 1991

[2] GONZÁLEZ, M.A., [El estudio de los fenómenos estelares en los santuarios prehistóricos](http://asturiense.blogspot.com.es/2015/02/el-estudio-de-los-fenomenos-estelares.html), Asturiensis Prouincia Indigena, 2015

[3] GONZÁLEZ GARCÍA, C., COSTA FERRER, L., BELMONTE, J. A., Solarist vs Lunatics: modelling patterns in megalithic astronomy, Lights and Shadows in Cultural Astronomy, 2007, pp. 23-30; ODEH, M. SH., New Criterion for Lunar Crescent Visibility, Experimental Astronomy, 18, 2004, pp. 39-64

[4] MARCIANO DA SILVA, C, The Spring Full Moon, Journal for History of Astronomy, v. 3, 4, pp. 475-478

[5] GONZÁLEZ, M.A., [Fecha Juliana y calendarios Gregoriano y Juliano]( http://asturiense.blogspot.com.es/2011/09/fecha-juliana-y-calendarios-gregoriano.html), Asturiensis Prouincia Indigena, 2011

[6] GONZÁLEZ, M.A., [La génesis del calendario: el calendario prehistórico](http://asturiense.blogspot.com.es/2011/11/la-genesis-del-calendario-el-calendario.html), Asturiensis Prouincia Indigena, 2011