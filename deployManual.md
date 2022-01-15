# Deploy manual

> La salida de las pruebas se encuentra en el fichero 
> [log/deployManual.log](https://github.com/silviaalejandra/todo-list-aws/blob/master/logs/deployManual.log)
> [log/controlDeployManual.log](https://github.com/silviaalejandra/todo-list-aws/blob/master/logs/controlDeployManual.log)

#### Deploy desde línea de comando en AWS
El primer deploy se llevó adelante por línea de comando desde una instancia de Cloud9 desplegada asociada al EC2.
Se utilizó el repositorio https://github.com/silviaalejandra/todo-list-aws en la rama feature. Y se utilizaron los servicios DynamoDB y S3 de AWS.

![Deploy 01](https://github.com/silviaalejandra/todo-list-aws/wiki/images/manualDeploy01.jpg)
![Deploy 02](https://github.com/silviaalejandra/todo-list-aws/wiki/images/manualDeploy02.jpg)
![Deploy 03](https://github.com/silviaalejandra/todo-list-aws/wiki/images/manualDeploy03.jpg)
![Deploy 04](https://github.com/silviaalejandra/todo-list-aws/wiki/images/manualDeploy04.jpg)

El yaml de deploy tiene configurada la salida con las url de los servicios. Los mismos se pueden verificar al finalizar la ejecución.
![Deploy 05](https://github.com/silviaalejandra/todo-list-aws/wiki/images/manualDeploy05.jpg)

A su vez se puede visualizar en AWS la creacion de una pila de CloudFormation con las funciones lambda y se puede ver el código de las mismas.
![Deploy 06](https://github.com/silviaalejandra/todo-list-aws/wiki/images/manualDeploy06.jpg)
![Deploy 07](https://github.com/silviaalejandra/todo-list-aws/wiki/images/manualDeploy07a.jpg)
![Deploy 08](https://github.com/silviaalejandra/todo-list-aws/wiki/images/manualDeploy07.jpg)

#### Control
Se pueden realizar las ejecuciones para impactar sobre los objetos en AWS.
![Test 01](https://github.com/silviaalejandra/todo-list-aws/wiki/images/manualDeploy08.jpg)
![Test 02](https://github.com/silviaalejandra/todo-list-aws/wiki/images/manualDeploy09.jpg)