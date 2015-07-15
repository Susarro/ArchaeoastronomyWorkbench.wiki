La aplicación necesita el entorno de ejecución de java (JRE) versión 8. Puedes descargarlo [aquí](https://www.java.com/es/download/).

El despliegue de la aplicación se ha realizado mediante Openshift. Aquí tienes el enlace: [http://archaeoastronomyworkbench-asturiense.rhcloud.com/asturiense/index.html](http://archaeoastronomyworkbench-asturiense.rhcloud.com/asturiense/index.html)  

Como se distribuye mediante Webstart necesita estar firmada, para lo cual he generado una clave sin utilizar un certificado de confianza. Si quieres ejecutarla desde el enlace anterior, tendrás que fiarte de mí. Para ello descarga el almacén de claves que he utilizado para firmarla: [http://archaeoastronomyworkbench-asturiense.rhcloud.com/asturiense/AsturienseStore.csr](http://archaeoastronomyworkbench-asturiense.rhcloud.com/asturiense/AsturienseStore.csr).

En el panel de control de java busca la pestaña **Seguridad**, y pulsa **Gestionar certificados**. En **Tipo de certificado** selecciona **CA de firmante**, pulsa el botón **Importar** y selecciona el archivo **AsturienseStore.csr** que has descargado previamente. 

Además necesitamos añadir el enlace a la **lista de excepción de sitios** que puedes encontrar en la pestaña de **Seguridad** anteriormente mencionada. Pulsa **Agregar** y añade el enlace **http://archaeoastronomyworkbench-asturiense.rhcloud.com/asturiense/**.