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


JSF Managed Bean es POJO registrado con JSF. El managed bean contiene el métodos getter, setter y lógica de negocio. JSF Managed beans funciona como modelo para los componentes en interfaz de usuario ya que almacena los datos utilizados por las páginas XHTML JSF. 

Con la ayuda de JSF el managed beab puede ser accedido desde las páginas JSF. En JSF 1.2, tenemos que registrar un managed bean en el archivo de configuración de JSF ***faces-config.xml***. Desde JSF 2.0 los managed beans pueden ser registrados mediante anotaciones.

```java
import javax.faces.bean.ManagedBean;
import javax.faces.bean.SessionScoped;

import java.io.Serializable;

@ManagedBean
@SessionScoped
public class UserBean implements Serializable {

  private static final long serialVersionUID = 1L;
  
  private String name;

  public String getName() {
    return name;
  }

  public void setName(String name) {
    this.name = name;
  }
  
  public String getSayWelcome(){
    if("".equals(name) || name ==null){
      return "Null Message";
    }else{
      return "Ajax message : Welcome " + name;
    }
  }
  
}
```
**@ManagedBean** Marca al managed bean con el nombre especificado en el atributo *name*.

Si no se especifica el atributo de nombre, el nombre de bean gestionado por defecto a simple nombre clase con primera letra en minúscula. En nuestro caso sería helloWorld.

Si "eager" se establece en "verdadera" el bean sera creado antes de que se solicite.si se marca la inicialización "lazy" se creará el bean sólo hasta que se solicita.


###Anotaciones Alcance

Anotaciones Alcance establecen el alcance para el bean gestionado. Si no se especifica el alcance luego del bean por defecto para solicitar ámbito. Podemos establecer el alcance del bean JSF como la siguiente lista.

* @RequestScoped bean lives as long as the HTTP request-response lives. It get created upon a HTTP request and get destroyed when the HTTP response associated with the HTTP request is finished.
* @NoneScoped bean stays as long as a single Expression Language(EL) evaluation. It get created upon an EL evaluation and get destroyed after the EL evaluation.
* @ViewScoped bean lives as long as user is interacting with the same JSF view in the browser window. It gets created upon a HTTP request and gets destroyed when users navigate to a different view.
* @SessionScoped bean lives as long as the HTTP session lives. It gets created upon the first HTTP request and gets destroyed when the HTTP session is invalidated.
* @ApplicationScoped bean lives as long as the web application lives. It gets created upon the first HTTP request or when the web application starts up and the eager=true attribute is set in @ManagedBean and gets destroyed when the web application shuts down.
* @CustomScoped bean lives as long as the bean's entry in the custom Map which is created for this scope lives.





El siguiente código va en helloAjax.xhtml.
Creamos un input text con **\<h:inputText\>** . y usamos en un **\<h:commandButton\>** para llamar al **\<f:ajax\>**.


```html
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" 
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml"
      xmlns:f="http://java.sun.com/jsf/core"      
      xmlns:h="http://java.sun.com/jsf/html">
  
    <h:body>
      <h:form>
      
        <h:inputText id="name" value="#{userBean.name}"></h:inputText>
        <h:commandButton value="Welcome Me">
           <f:ajax execute="name" render="output" />
        </h:commandButton>
        
        <h2><h:outputText id="output" value="#{userBean.sayWelcome}" /></h2>
        
      </h:form>

  </h:body>
</html>
```

Lo probamos con: 

***http://localhost:8080/JavaServerFaces/helloAjax.jsf***

