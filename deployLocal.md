# Deploy Local

> La salida de las pruebas se encuentra en el fichero 
> [log/buildLocal.log](https://github.com/silviaalejandra/todo-list-aws/wiki/logs/buildLocal.log)
> [log/salidaBuildLocal.log](https://github.com/silviaalejandra/todo-list-aws/wiki/logs/salidaBuildLocal.log)

## Deploy Local
La compilacion y el deploy se llevaron adelante por línea de comando desde una instancia de Cloud9 desplegada asociada al EC2.
Se utilizó el repositorio https://github.com/silviaalejandra/todo-list-aws creandi una rama "feature" sobre la cual se fueron commiteando los cambios necesarios.

#### DynamoDB
Para el despliegue local se requirió de la instalacion de una base DynamoDB local. Se utilizó la version dockerizada oficial
![DynamoDB - Download e instalación 01](https://github.com/silviaalejandra/todo-list-aws/wiki/images/localDeploy01.jpg)
![DynamoDB - Download e instalación 02](https://github.com/silviaalejandra/todo-list-aws/wiki/images/localDeploy02.jpg)

Para asegurar el funcionamiento se ingresó en el archivo /etc/hosts una entrada para dynamodb
```
127.0.0.1   dynamodb
```
![DynamoDB - Ejecución](https://github.com/silviaalejandra/todo-list-aws/wiki/images/localDeploy03.jpg)

Luego de ejecutada la base se creó una tabla local-TodosDynamoDbTable
![DynamoDB - Creación de tabla](https://github.com/silviaalejandra/todo-list-aws/wiki/images/localDeploy04.jpg)

#### Build y ejecución
Finalmente se ejecuta el build del aplicativo con el framework SAM. Se elige la opción de compilar con un contenedor. Luego se levantan los servicios locales. 
![Build](https://github.com/silviaalejandra/todo-list-aws/wiki/images/localDeploy05.jpg)

#### Control
Se testea el resultado de la aplicacion local
![Test 01](https://github.com/silviaalejandra/todo-list-aws/wiki/images/localDeploy06.jpg)
![Test 02](https://github.com/silviaalejandra/todo-list-aws/wiki/images/localDeploy07.jpg)