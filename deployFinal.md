# Deploy final

**Luego de ajustar detalles menores y los test unitarios de la funcion translate en busqueda de mejoras de cobertura, se  hizo un último despliegue sobre ambientes TEST y PRODUCCION integrado en un único pipeline**

A continuacion se deja evidencia completa del mismo. 

## Despliegue Jenkins

El despliegue se ejecutó de forma automática luego de detectar cambios en el repositorio, en la rama Develop

![lastDeploy 01](https://github.com/silviaalejandra/todo-list-aws/wiki/images/lastDeployManual08.png)

> Log de la ejecucion PIPELINE-FULL-CD#11 en [log/lastDeployFullCICD.log](https://github.com/silviaalejandra/todo-list-aws/wiki/logs/lastDeployFullCICD.log)

El deploy encadenó la ejecución en staging con el pipeline que ejecuta la rama develop

![lastDeploy 02](https://github.com/silviaalejandra/todo-list-aws/wiki/images/lastDeployManual05.png)

> Log de la ejecucion pipeline_deploy_parameter/develop#18 en [log/lastDeployFullCICDdevelop.log](https://github.com/silviaalejandra/todo-list-aws/wiki/logs/lastDeployFullCICDdevelop.log)

![lastDeploy 03](https://github.com/silviaalejandra/todo-list-aws/wiki/images/lastDeployManual06.png)

Y luego encadenó la ejecución en production con el pipeline que ejecuta la rama master

![lastDeploy 04](https://github.com/silviaalejandra/todo-list-aws/wiki/images/lastDeployManual07.png)

> Log de la ejecucion pipeline_deploy_parameter/master#13 en [log/lastDeployFullCICDmaster.log](https://github.com/silviaalejandra/todo-list-aws/wiki/logs/lastDeployFullCICDmaster.log)

## Objetos AWS

A continuacion se muestran los objetos generados con los distintos despliegues en AWS. Las bases Dynamo y los stack de CloudFormation de cada entorno

**DynamoDB**
![lastDeploy 05](https://github.com/silviaalejandra/todo-list-aws/wiki/images/lastDeployManual10.png)

**CloudFormation Stacks**
![lastDeploy 06](https://github.com/silviaalejandra/todo-list-aws/wiki/images/lastDeployManual09.png)

## Pruebas finales de traduccion

Luego del deploy final se obtuvieron las evidencias de la función Translate

![lastDeploy 07](https://github.com/silviaalejandra/todo-list-aws/wiki/images/lastDeployManual04.png)