# Creacion Buckets S3

## Creacion Buckets S3

Se realizó para el ejercicio la creacion de tres buckets S3 de forma manual para los despliegues de AWS.
![Buckets S3](https://github.com/silviaalejandra/todo-list-aws/wiki/images/S301.jpg)

Luego se actualizó el archivo samconfig.toml para realizar la ejecucion del deploy sin guía, tomando este archivo de parametros

```
version = 0.1
[default]
[default.deploy]
[default.deploy.parameters]
stack_name = "todo-list-aws"
s3_bucket = "aws-sam-cli-managed-default-samclisourcebucket-silgonza.s3unir" #Incluir bucket propio


[staging]
[staging.deploy]
[staging.deploy.parameters]
stack_name = "todo-list-aws-staging"
s3_bucket = "aws-sam-cli-managed-staging-samclisourcebucket-silgonza.s3unir" #Incluir bucket propio


[production]
[production.deploy]
[production.deploy.parameters]
stack_name = "todo-list-aws-production"
s3_bucket = "aws-sam-cli-managed-prod-samclisourcebucket-silgonza.s3unir" #Incluir bucket propio

```