Welcome to the RESTfulWS wiki!

Acerca de:
Proyecto RESTfulWS, de la materia Computación Avanzada en JAVA



Proyecto:
El producto final serán unos RESTful Web Services que provean las siguientes funcionalidades: 

• Recurso para descargar, subir y borrar archivos especificados en el parámetro path por medio de los métodos GET, 
  POST y DELETE, respectivamente. 
• Recurso para listar contenidos de un directorio en específico por medio del parámetro dir. Los archivos listados generan 
  un link para su descarga por medio del recurso file/. 
• Recurso para crear (enviar) y listar el registro de las notificaciones. 
• Recurso para obtener colección usuarios. 
• Recurso principal el cual contiene los recursos disponibles: user, directory, file, notify. 


Recurso file 
El recurso file se encargará de descargar y borrar archivos especificados en el parámetro de solicitud path y subir archivos con los parámetros file de tipo MultipartFile; name para el nombre y dir para el directorio objetivo.


Recurso directory 
El recurso directory se encargará de listar el contenido de un directorio especificado en el parámetro dir.


Recurso notify 
El recurso notify se encargará enviar y listar el registro de notificaciones.


Recurso user 
El recurso user se encargará de crear, listar, borrar usuarios en una base de datos simulada en un HashMap


Recurso index o raiz 
El recurso index se encargará listar los recursos disponibles en el API.

