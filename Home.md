Estudiantes: Steven Vargas B78013 Eyleen Quiros B76084

Descripción del Proyecto

En este trabajo se modifico un servidor FTP que tiene la capacidad de registrar nuevos usuarios y crearles una carpeta propia, que también permite a aquellos usuarios que ya se encuentran registrados tener acceso a la carpeta y a los archivos que se encuentran guardados en el servidor, así como almacenar nuevos archivos en su carpeta asociada. También se cuenta con un cliente FTP modificado, que le permite conectarse al servidor ingresando sus credenciales, registradas por el administrado. El cliente tiene acceso a su carpeta asociada, puede enviar nuevos archivos y obtener los que ya se encuentran guardados. Además, el cliente se encuentra asociado a una carpeta en su computadora y cuando esta sufra un cambio, estos serán reflejados en el servidor. Tanto para el servidor como para el cliente los archivos que envíen y reciban se van a encontrar encriptados por lo que ellos serán los encargados de encriptar y descencriptar.

Objetivos

Modificar un servidor FTP que pueda encriptar y desencriptar texto para guardar y enviar sus archivos 

Modificar un cliente FTP con acceso al servidor para enviar y obtener archivos encriptados.

Comprobar en el cliente si los archivos de la carpeta asociada en su computadora ha sido modificada, para mantenerlos actualizados en el servidor.

Referencias

Para manejo de sockets en cliente y servidor: https://www.baeldung.com/a-guide-to-java-sockets

Para transferencia de archivos por sockets: https://aprenderaprogramar.com/foros/index.php?topic=3880.0

Para acceso a las carpetas ubicadas en el servidor: https://www.campusmvp.es/recursos/post/java-como-listar-filtrar-y-obtener-informacion-de-carpetas-y-archivos.aspx

Para el "filechooser" que permite seleccionar el directorio donde se va a guardar el archivo: https://www.rgagnon.com/javadetails/java-0370.html

Para conectar y accesar a la base de datos: proyectos previos propios

Para el uso del JTree que permite mostrar los archivos presentes del lado del servidor https://docs.oracle.com/javase/tutorial/uiswing/components/tree.html

Para encriptar y desencriptar texto http://chuwiki.chuidiang.org/index.php?title=Encriptacion_con_Java y https://www.albertcoronado.com/2019/05/15/encriptar-y-desencriptar-datos-en-java/

Para comprobar cambios en los archivos de la carpeta: https://www.rgagnon.com/javadetails/java-0490.html  

Para minimizar a la bandeja las ventanas: https://docs.oracle.com/javase/tutorial/uiswing/misc/systemtray.html