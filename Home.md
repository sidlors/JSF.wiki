##Welcome to the JSF wiki!
###Aplicación JSF Arquitectura 

Un JSF es similar a cualquier otra aplicación web basada en la tecnología de Java; que se ejecuta en un contenedor de servlets Java y contiene 

* Componentes JavaBeans como modelos que contienen funcionalidad específica de la aplicación y los datos de una biblioteca de etiquetas personalizadas para la representación de los controladores de eventos y validadores 
* Una biblioteca de etiquetas personalizadas para la prestación de los componentes de interfaz de usuario 
* Componentes UI representadas como objetos con estado en el Servidor
* Clases auxiliares del lado del servidor
* Validadores, controladores de eventos y controladores de navegación de archivos de recursos de configuración de aplicaciones para la configuración de recursos de la aplicación.

![](http://www.tutorialspoint.com/jsf/images/jsf_architectute.jpg)

Hay controladores que se pueden utilizar para realizar actions.UI usuario puede ser creado por los autores de páginas web y la lógica de negocio puede ser utilizado por los granos gestionados.

JSF proporciona varios mecanismos para la prestación de un componente individual. Es hasta el diseñador de páginas web para recoger la representación deseada, y el desarrollador de aplicaciones no necesita saber qué mecanismo se utiliza para representar un componente JSF interfaz de usuario.

###Ciclo de Vida

JSF ciclo de vida de la aplicación consiste en seis fases que son las siguientes

* Restaurar vista fase
* Aplicar los valores de fase de solicitud; eventos de procesos
* Validaciones de proceso de fase; eventos de procesos
* Actualización modelo de valores de fase; eventos de procesos
* Invoque fase de aplicación; eventos de procesos
* Render fase de respuesta

![](http://www.tutorialspoint.com/jsf/images/jsf_life_cycle.jpg)

