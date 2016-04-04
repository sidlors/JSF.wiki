##PrimeFaces

En una definición simple PrimeFaces es una mina de oro para los desarrolladores de JSF. Técnicamente hablando, PrimeFaces es un conjunto completo de más de 100 componentes de interfaz de usuario compatibles con HTML5. Además de la excelente apariencia, los componentes PrimeFaces soportan capacidades AJAX de granularidad fina; Son sensibles, elegantes, elegibles y son compatibles con cualquier navegador moderno y dispositivos (desde escritorio hasta los dispositivos móviles). 

PrimeFaces es una extension de una biblioteca de componentes de código abierto ligero para JSF 2.0. Además, hay que mencionar el primer interfaz de usuario, que es un spin-off de PrimeFaces y es una colección de widgets de JavaScript ricos basados ​​en la interfaz de usuario jQuery. 

PrimeUI 3.0 está disponible desde el primer Elementos, que es el WebComponents biblioteca para crear interfaces de usuario de forma declarativa con elementos HTML personalizado. Prácticamente, el primer Elements es una biblioteca de complemento para Prime. Y, no olvidemos el proyecto WIP nombrado Primer GN, que es una colección de componentes de interfaz de usuario ricas para AngularJS2. Todas estas maravillas fueron desarrollados por el equipo de PrimeFaces y se definen como el "Framework GUI de Java EE primario".

###Libreria en Maven

Para importar la dependencia en un proyecto maven usamos su archetype

```xml
<dependency>
   <groupId>org.primefaces</groupId>
   <artifactId>primefaces</artifactId>
   <version>5.3</version>
</dependency>
````

Una de las características más potentes de PrimeFaces consiste en el soporte de AJAX para todos sus componentes. Debido a que somos desarrolladores de JSF, debemos estar familiarizados con **<f: ajax />**, pero PrimeFaces viene con una versión mejorada de esta etiqueta, llamada **<p: ajax />**. La <p: ajax /> tiene las mismas funcionalidades básicas como <f: ajax />; que nos permite indicar los componentes para procesar a través de atributos de proceso (alias <f: ajax ejecutar>) y los componentes para actualizar a través del atributo de actualización (alias <f: ajax render>). Además, <p: ajax /> está integrado con <p: ajaxStatus /> (esto es un indicador global y configurable para proporcionar información acerca de la petición AJAX en curso), permite el uso de parámetros de devolución de llamada, utiliza jQuery para la manipulación DOM, y apoya la palabra clave @parent. Sin embargo, <p: ajax /> no acepta hijos.

Aquí se trata de un fragmento de una llamada mediante <p: ajax />:

```xhtml
<h:form>
   <p:inputText value="#{fooBean.fooValue}">
      <p:ajax event="fooEvent" update="fooId" listener="#{fooBean.fooListener}" />
   </p:inputText>
   <h:outputText id="fooId"
      value="#{fooBean.fooValue}" />
</h:form>
```

Para proporcionar comentarios sobre la petición AJAX en curso, PrimeFaces viene con un componente de estado expuestas a través de la etiqueta <p: ajaxStatus /> . Este componente se puede utilizar con un enfoque dfacet-driven o mediante callbacks. Esto funcionará a nivel global o a nivel de vista, lo que significa que cualquier petición AJAX en la página será supervisado por <t: ajaxStatus />. Por ejemplo, si se elige el enfoque facet-driven podemos guiarnos en este esqueleto:

```xhtml
<p:ajaxStatus>
   <f:facet name="default">
      // a text or an image to be displayed by default
   </f:facet>

   <f:facet name="start">
      // a text or an image (animated GIF) to be displayed
      // during AJAX request processing
   </f:facet>

   <f:facet name="complete">
      // a text or an image to be displayed after the AJAX
      // request was processed
   </f:facet>
</p:ajaxStatus>
```

O, si se basan en callbacks, se puede dar forma fácilmente un diálogo modal que aparece cuando una petición AJAX se procesa:

```xhtml
<p:ajaxStatus onstart="PF('fooDialog').show()"
              onsuccess="PF('fooDialog').hide()" />

<p:dialog widgetVar="'fooDialog'" modal="true"
             draggable="false"
          closable="false" resizable="false"
             showHeader="false">
   // add the dialog content here
</p:dialog>
```


Esto fue sólo una pequeña introducción en PrimeFaces AJAX Core.  PrimeFaces puede explorar más utilerias tales como Polls, RemoteCommand,  partial submit,etc...

###Inputs

Para recoger los datos del usuario, PrimeFaces viene con más de 25 componentes dedicados. Puedes pensar en un componente de entrada ... y PrimeFaces lo tiene! Podemos decir que en la primera categoría de componentes de entrada tenemos los componentes que existen en JSF también, como <h: inputText />, <h: selectManyCheckbox />, <h: selectOneMenu />, <h: inputTextarea /> , y así. 

Cada uno de estos componentes ha sido mejorada por PrimeFaces y mejorado con más características y atributos. Por ejemplo, PrimeFaces InputText extiende InputText estándar con capacidades de desollar, mientras que el PrimeFaces SelectManyMenu ofrece una versión avanzada de SelectManyMenu estándar que nos permite mostrar casillas de verificación, imágenes, y similares, en la lista de elementos a través de <p: ​​Columna />. 

El PrimeFaces InputTextarea extiende InputTextarea estándar con AutoComplete AUTORESIZE, caracteres restantes mostrador, y características de tematización. 

En la segunda categoría de componentes de entrada, tenemos componentes que no existen en el núcleo JSF; algunos de ellos no existe en otras extensiones JSF, tampoco. Estos componentes son poderosos y cada uno de ellos se implementa como un componente del lado del servidor web de alto rendimiento. Por ejemplo, se necesita un calendario fresco en su página? Simplemente tratar el componente PrimeFaces Calendario. Entre otros, se puede elegir entre el calendario en línea:

```xhtml
<p:calendar id="inline" value="#{fooBean.fooDate}"     mode="inline" />
```

Un popup calendar:

```xhtml
<p:calendar id="popup" value="#{fooBean.fooDate}" />
```

solo la leccion de tiempo:

```xhtml
<p:calendar id="time" value="#{fooBean.fooDate}" pattern="HH:mm" timeOnly="true" />
```

O, tal vez necesitamos un componente con buen aspecto de calificación. 
¿Hay en PrimeFaces componente de rating de callback, cancelacion y de sólo lectura? 

El siguiente fragmento de código hará que un componente de calificación con opcion de cancelacion de voto AJAX:

```xhtml
<p:rating value="#{fooBean.fooRatingValue}">
   <p:ajax event="rate" listener="#{fooBean.onrate}"   update="..." />
   <p:ajax event="cancel" listener="#{fooBean.oncancel}"  update="..." />
</p:rating>
```
