# Armado de la instancia EC2

## Grupo de seguridad
Se realizó la apertura de puertos adicionales a los sugeridos para dar soporte a las aplicaciones de la práctica y aplicaciones iniciales.

|Puerto                |Aplicación                                                    |
|----------------|-------------------------------|
|8081|Se apertura el puerto para Jenkins. Se toma esta decisión debido a que se sugiere el puerto 8080 para el aplicativo que forma parte de TodoList de la práctica            |
|9443          |Se utiliza el aplicativo Portainer como soporte para gestion de contenedores / redes / imágenes docker [Doc Portainer](https://docs.portainer.io/)|
|9000|Se utiliza el aplicativo Portainer. Si bien la herramienta genera un certificado y publica en puerto 9443, la documentación sugiere habilitar el 9000 como parte de la configuración 
|8001 	         |Puerto para la aplicación Portainer|
|8080 	         |Puerto para la aplicación de TodoList|

![Instancia EC2 - Grupo de seguridad](https://github.com/silviaalejandra/todo-list-aws/wiki/images/EC201.jpg)
![Instancia EC2 - Detalle puertos](https://github.com/silviaalejandra/todo-list-aws/wiki/images/EC202.jpg)