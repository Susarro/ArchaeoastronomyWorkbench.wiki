Un **Estudio** es un conjunto homogéneo de direcciones celestes que vamos a analizar con el fin de obtener su patrón de alineamientos principales y poder valorar la intencionalidad respecto a un esquema definido por  solsticios, equinoccios, fiestas de media estación y lunasticios [1]. Este conjunto puede ser una población de orientaciones del eje principal de cierto tipo de monumentos, o de alineamientos con las marcas del horizonte más conspicuas visibles desde un conjunto de estaciones de arte rupestre, o de direcciones definidas por los propios grabados y pinturas, etc. Desde la opción de **Menú** podemos crear un nuevo proyecto o abrir uno ya existente. En cualquier caso se mostrará una pestaña con el nombre del estudio y dos menús: **Archivo** y **Análisis**.


El menú **Archivo** nos permite añadir nuevos alineamientos con la opción Nuevo alineamiento, Guardar el proyecto o Exportar el proyecto en forma de fichero CSV (Comma-Separated Values).

El menú **Análisis** nos permite aplicar al estudio dos tipos de análisis: **Estudio estadístico de probabilidad** de alineamientos casuales, atendiendo a dos criterios: Rosenfeldt o Bernoulli, y **Función de densidad de probabilidad**.

# 1.- Archivo

## 1.1.- Añadir, eliminar y editar alineamientos

La opción de menú **Nuevo alineamiento** permite añadir un nuevo alineamiento al estudio abierto. Se abrirá un cuadro de diálogo que requerirá introducir información relativa al origen o punto de observación y al propio alineamiento. La información requerida para el origen es su nombre y las coordenadas de su ubicación: latitud, longitud y altitud. El alineamiento, que debemos identificar con un nombre en el campo **Referencia**, va a consistir en un valor de acimut y elevación que traduciremos finalmente en un valor de declinación astronómica. Podemos introducir directamente los valores de acimut y elevación o, si activamos la opción **Coordenadas**, las coordenadas de la referencia en el horizonte que, junto con las coordenadas del origen, definen el alineamiento. Es importante señalar, que si elegimos esta segunda modalidad para calcular el alineamiento, las coordenadas del origen y de la referencia deben ser precisas mientras que, si introducimos directamente los valores de acimut y elevación, las coordenadas del origen pueden ser aproximadas. Finalmente el alineamiento se añade a una tabla.

Podemos eliminar un alineamiento del proyecto si lo seleccionamos, desplegamos su menú contextual y seleccionamos la opción **Eliminar**, o podemos modificar su información si elegimos la opción **Editar** del mismo menú contextual.

## 1.2.- Guardar estudio

La opción de menú **Guardar** permite almacenar el proyecto en un archivo con formato XML (eXtensible Markup Language) pero con extensión propietaria AWB.

## 1.3.- Exportar estudio

La opción de menú **Exportar** permite exportar el proyecto en un archivo con formato CSV (Comma-Separated Values).

## 1.4.- Operaciones con el alineamiento

Al seleccionar un alineamiento del proyecto aparecerá en la derecha el panel relativo al alineamiento con dos pestañas **Detalles**, con información detallada del alineamiento, y **Validación**, que proporciona herramientas de validación que explicaremos más adelante.

La pestaña **Detalles** muestra información detallada del alineamiento a la que podemos añadir una imagen descriptiva. Para ello pulsaremos el botón **Actualizar** que abrirá un cuadro de diálogo con todas las imágenes importadas en el proyecto y los botones **Importar**, **Aceptar** y **Cancelar**. Si pulsamos el botón Importar se abrirá un cuadro de diálogo de selección de archivos que utilizaremos para buscar la ubicación en el sistema de archivos de la imagen deseada, copiarla en la carpeta de imágenes del proyecto y mostrarla en el cuadro de diálogo de imágenes importadas. Si seleccionamos una de las imágenes importadas y pulsamos el botón **Aceptar**  asociaremos la imagen al alineamiento y la mostraremos en los **Detalles** del alineamiento. El botón **Borrar** elimina la asociación con la imagen.

La pestaña **Validación** permite validar un alineamiento en relación con solsticios, equinoccios, fiestas de media estación y lunasticios. En el desplegable **Fenómeno** elegiremos el fenómeno a considerar que puede ser: **Solsticio de invierno**, **Solsticio de verano**, **Imbolc/Samain**, **Beltaine/Lugnasad**, **Lunasticio Mayor Sur**, **Lunasticio Mayor Norte**, **Lunasticio Menor Sur**, **Lunasticio Menor Norte** o **Ninguno**. En Año debemos introducir la fecha de referencia. Después de seleccionar el fenómeno cambiará el color de un led situado a la derecha: verde si el error de acimut  es inferior a 1º o rojo en caso contrario. Si la validación se ha realizado con éxito, es decir, si el error ha sido inferior a 1º, el fenómeno referenciado es actualizado en el campo Observaciones del alineamiento. Si el fenómeno seleccionado fuera Ninguno se borrará el contenido del campo Observaciones.

# 2.- Análisis

Este menú nos permite realizar dos tipos de análisis estadísticos: **Estudio estadístico de probabilidad de alineamientos casuales** y obtener una estimación de la **Función de densidad de probabilidad** con núcleo gaussiano de la población de declinaciones del estudio.

## 2.1.- Estudio estadístico de probabilidad de alineamientos casuales

Nuestro estudio consta de varios alineamientos medidos algunos de los cuales se consideran aciertos al haber sido validados mediante el procedimiento descrito en el apartado 2.1.4. Esta opción proporciona el valor de probabilidad de que los aciertos obtenidos entre el total responda a la simple casualidad. Podemos utilizar dos criterios: Proceso de **Bernoulli**[3] y **Rosenfeldt**[4].

## 2.2.- Función de densidad de probabilidad

Esta opción permite obtener una estimación, utilizando un núcleo gaussiano, de la función de densidad de probabilidad de la población de declinaciones astronómicas que integran el estudio. Aparecerá un cuadro de diálogo que requiere introducir la desviación típica del núcleo gaussiano, las declinaciones inicial y final y el paso de declinación.

# Referencias

[1] GONZÁLEZ, M.A., [La génesis del calendario: el calendario prehistórico](http://asturiense.blogspot.com.es/2011/11/la-genesis-del-calendario-el-calendario.html), Asturiensis Prouincia Indigena, 2011

[2] GONZÁLEZ, M.A., [Lunasticio](http://asturiense.blogspot.com.es/2012/07/lunasticio.html), Asturiensis Prouincia Indigena, 2012

[3] RUGGLES, C.L.N., Astronomy in prehistoric Britain and Ireland, Yale University Press, 1999. pp. 42-43

[4] ROSENFELDT, G., A statistical method of evaluating megalithic observatories, Archaeoastronomy nº 7, Journal for the History of Astronomy, XV, 1984, pp. S111-S118