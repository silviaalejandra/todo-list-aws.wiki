# Deploy Producción

## Creacion pipeline
Para el deploy de Producción se utilizó el job mergeado para stage.
Solo ejecuta en rama master para seguridad del despliegue.
```
 stage('controlenvironment'){
        when {
            not {
                branch 'master'
            }
        }
            steps{
                script {
                    if ( params.ENVIRONMENT == 'production' ) {
                        error "No cumple las condiciones para implementar en ${ENVIRONMENT} desde una rama de feature/dev"
                    }
                }
            }
        }
```
![Prod 01](https://github.com/silviaalejandra/todo-list-aws/wiki/images/prodDeploy01.jpg)