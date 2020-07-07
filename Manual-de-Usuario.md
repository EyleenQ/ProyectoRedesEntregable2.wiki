# Manual de Usuario

Software Requerido

* JAVA 1.8.0 -Versión IDE de Java
* JDK Java 8 - Version del JDK
* NetBeans 8.2 - Versión del IDE

Como Administrador:

La vista cuenta con dos secciones para ingresar datos y un botón.

1. El nombre de usuario
1. La contraseña

![Imagen donde se registra usuario](https://github.com/EyleenQ/ProyectoRedesEntregable2/blob/master/Imagenes/Registrar%20usuario.png)

Una vez ingresado los datos selecciona el botón para registrar al nuevo usuario.

La carpeta del nuevo usuario registrado se creara en la carpeta "Archivos" ubicada en la raíz del proyecto y que se muestra en la siguiente imagen:

![Carpeta Archivos](https://github.com/EyleenQ/ProyectoRedesEntregable2/blob/master/Imagenes/localizacion.PNG)

Como Usuario

La vista cuenta con cuatro espacios para ingresar información, un botón para conectar.

![Interfaz Cliente](https://github.com/EyleenQ/ProyectoRedesEntregable2/blob/master/Imagenes/cliente.PNG)

La carpeta del usuario conectado se encuentra en la carpeta "Archivos" ubicada en la raíz del proyecto y que se muestra en la siguiente imagen:

![Carpeta Archivos](https://github.com/EyleenQ/ProyectoRedesEntregable2/blob/master/Imagenes/localizacionClient.PNG)

1. Inicia sesión

El usuario debe ingresar, su nombre de usuario, contraseña, la dirección del servidor y el puerto(5555).
Luego selecciona el botón de Conectar.
Se le mostrara un ventana con el resultado
De haber algún fallo, se le mostrara que no se pudo iniciar sesión.
Si la información es correcta, se le mostrara el éxito del inicio de sesión.

2. Guardar, eliminar y modificar archivos

Para guardar un archivo en el servidor el usuario tendrá que agregarlo a la carpeta que se encuentra conectada al servidor.Si el usuario modifica o elimina un archivo en su carpeta, dichos cambios se realizaran automáticamente en su carpeta asociada en el servidor.

Para Usuario y Administrador

La ventana del cliente y el administrador se puede minimizar en la opcion que se marca en rojo en la siguiente imagen

![Minimizar](https://github.com/EyleenQ/ProyectoRedesEntregable2/blob/master/Imagenes/minimizar.PNG)

Cuando se realice dicha acción el sistema se seguirá ejecutando y el icono de la ventana desaparecerá de la barra de tareas.

Para volver a mostrar la ventana que se minimizo se debe seleccionar con clic derecho en la bandeja del sistema el icono de flor que se muestra en la siguiente imagen.

![Icono de flor en la bandeja del sistema](https://github.com/EyleenQ/ProyectoRedesEntregable2/blob/master/Imagenes/icono.png)

Donde aparecerá la opción de "Abrir" y "Salir", también aparecerá otra palabra que puede ser "Servidor" o "Cliente", que indican el proyecto que se esta ejecutando y sobre el cual tendrán efecto las otras dos opciones.

![Opciones "Abrir" y "Salir"](https://github.com/EyleenQ/ProyectoRedesEntregable2/blob/master/Imagenes/opciones.png)

* Seleccionar "Abrir" para volver a mostrar la ventana.
* Seleccionar "Salir" y se cerrara el proyecto que se este ejecutando.

# Manual de usuario técnico

Software Requerido

Para el cliente

* JAVA 1.8.0 -Versión IDE de Java
* JDK Java 8 - Version del JDK
* NetBeans 8.2 - Versión del IDE

Para el server

* JAVA 1.8.0 -Versión IDE de Java
* JDK Java 8 - Version del JDK
* NetBeans 8.2 - Versión del IDE
* MySQL Workbench 8.0 - Versión de la base de datos

## Clonar Proyecto

Utilizando la información previa, se instalan las herramientas. Una vez están listas se puede clonar el repositorio.

1. Abrir NetBeans ir a Team->Git->Clone

![Pasos para clonar](https://github.com/EyleenQ/ProyectoRedesEntregable2/blob/master/Imagenes/Clonar.png)

2. En el campo que dice Url del repositorio se ingresa https://github.com/EyleenQ/ProyectoRedesEntregable2.git	

3. En los campo para usuario y clave se ingresar las credenciales correctas.

![Ingreso de credenciales y repositorio](https://github.com/EyleenQ/ProyectoRedesEntregable2/blob/master/Imagenes/clon.PNG)

4. Después dar clic al botón de siguiente y se debe seleccionar la casilla que dice master.

![Selección del master](https://github.com/EyleenQ/ProyectoRedesEntregable2/blob/master/Imagenes/master.png)

## Instalar Proyecto

* Una vez se tenga el proyecto clonado en NetBeans se debe hacer lo siguiente:
* Abrir el proyecto que desea ejecutar(FTPServer o FTPCliente)
* Buscar la raíz del proyecto y posicionarse sobre esta, específicamente sobre el nombre
* Revisar que tenga los requerimientos asociados mencionados.
* Colocarse en la raíz del proyecto.
* Seleccionar click derecho sobre el proyecto>Build.

![Imagen ejecutar con Build](https://github.com/EyleenQ/ProyectoRedesEntregable2/blob/master/Imagenes/Run.png)

## Setup Base de datos

Abrir MySQL Workbench 8.0 Selecciona la opción de agregar nueva conexión. Para crear la base de datos, solamente debe seguir la estructura que se muestra [aquí](https://github.com/EyleenQ/ProyectoRedesEntregable2/wiki/Script-Base-de-Datos).
Una vez creada, se debe acceder a la carpeta del proyecto>Source Packages>ConexionBaseDatos>ConexionSQL e ingresar las credenciales necesarias para que pueda realizar la conexión con la base de datos de acuerdo con la dirección del servidor de base de datos que esté utilizando.

## Ejecutar Aplicación

Cuando todos los requerimientos estén instalados y listos, se podrá ejecutar la aplicación siguiendo los siguientes pasos: 

1. Abrir NetBeans 8.2

2. Clic derecho sobre el proyecto que fue anteriormente descargado

3. Seleccionar el botón de Run

![Imagen ejecutar con Run](https://github.com/EyleenQ/ProyectoRedesEntregable2/blob/master/Imagenes/Run.png)

## Resultados

Cuando el aplicación esta corriendo

### El Servidor:

Podremos ingresar los datos de un nuevo usuario y registrarlos en la base de datos y crear su carpeta asociada. También se podrá permitir la conexión con los clientes, así como enviar, recibir y eliminar archivos del cliente conectado.

### El Cliente:

Tendremos la opción de ingresar los datos para establecer conexión con el servidor. Una vez establecida la conexión, si no hay una carpeta en el cliente con el usuario que se conecto, entonces se creara una con el nombre del usuario y se cargaran los archivos que están en el servidor en su carpeta asociada. En el caso contrario de que si exista una carpeta asociada, se comprobaran los archivos de ambas para que los datos del servidor y el cliente sean iguales, para esto se enviaran y recibirán los archivos necesarios.

Una vez finalizado completamente la conexión inicial, si le cliente realiza algún cambio en su carpeta, como añadir, eliminar o modificar un archivo, automáticamente estos cambios serán realizados en la carpeta asociada en el servidor.

## Clase Utilizada

Para el desarrollo de este proyecto se utilizo la clase de Usuario y se puede ver su estructura  [aquí](https://github.com/EyleenQ/ProyectoRedesEntregable2/wiki/Diagrama).

