AJAX significa Asynchronous JavaScript y XML. Es una técnica para utilizar HTTPXMLObject de JavaScript para enviar datos al servidor y recibir datos desde el servidor de forma asincrónica. 

En Ajax se realizan intercambios de datos con el servidor actualizando solo partes de la página web sin tener que recargar toda la página. JSF es compatible con la llamada Ajax con Etiqueta ajax **f:ajax** . A continuación se muestra una sencilla etiqueta JSF.

```html
<f:ajax execute="input-component-name" render="output-component-name" />
```

###Tag Attributes
|Attribute	|Description|
|---|---|
|disabled|	If true, the Ajax behavior will be applied to any parent or child components. If false, the Ajax behavior will be disabled.|
|event|	The event that will invoke Ajax requests, for example "click", "change", "blur", "keypress", etc.
|execute|	A space-separated List of IDs for components that should be included in the Ajax request.|
|immediate|	If "true" behavior events generated are broadcast during Apply Request Values phase. Otherwise, the events will be broadcast during Invoke Applications phase.|
|listener|	An EL expression for a method in a backing bean called during the Ajax request.|
|onerror|	The name of a JavaScript callback function in case of an error during the Ajax request.|
|onevent|	The name of a JavaScript callback function to handle UI events.|
|render|	A space-separated list of IDs of components that will be updated after an Ajax request.|
