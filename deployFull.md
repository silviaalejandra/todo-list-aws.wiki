# Deploy Stage y Producción full CD

> La salida de las pruebas se encuentra en el fichero 
> [log/fullCDPipelineAuto.log](https://github.com/silviaalejandra/todo-list-aws/blob/master/logs/fullCDPipelineAuto.log) para la ejecucion automatica.

## Creacion pipeline

Se mantiene la estrategia de tomar los pipelines del repositorio.
Se modificó el pipeline entregado en el repo original para invocar los jobs asociados al pipeline multibranch de la solucion presentada por esta alumna.
```
stage('Staging'){
            steps{
                echo 'Starting staging job'
                build job: 'pipeline_deploy_parameter/develop', parameters: [
                      string(name:'ENVIRONMENT', value: "staging")]
            }
        }
```
```        
        stage('Production'){
            steps{
                
                echo 'Starting production job'
                build job: 'pipeline_deploy_parameter/master', parameters: [
                      string(name:'ENVIRONMENT', value: "production")]
```

A diferencia de los pipelines anteriores, la solución del presente pipeline requiere de una conexion SSH con GitHub.
Se crearon los juegos de llaves y se generó la entrada en el vaúl de Jenkins para el uso.
![Claves 01](https://github.com/silviaalejandra/todo-list-aws/wiki/images/fullDeploy01.jpg)

#### Ejecución automática
Se creó el job en Jenkins preparado para consultar el repositorio y ejecutar ante cambios. Se utilizó un control sobre el repositorio rama develop debido a que la lógica del pipeline luego mergea los cambios con master.
![FULLPipe 01](https://github.com/silviaalejandra/todo-list-aws/wiki/images/fullDeploy02.jpg)

![FULLPipe 02](https://github.com/silviaalejandra/todo-list-aws/wiki/images/fullDeploy03.jpg)
![FULLPipe 03](https://github.com/silviaalejandra/todo-list-aws/wiki/images/fullDeploy04.jpg)
![FULLPipe 04](https://github.com/silviaalejandra/todo-list-aws/wiki/images/fullDeploy05.jpg)
![FULLPipe 05](https://github.com/silviaalejandra/todo-list-aws/wiki/images/fullDeploy06.jpg)