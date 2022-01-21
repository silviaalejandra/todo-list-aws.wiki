# Deploy de la función Translate

## Inclusion en test unitario y estático

Se modificó el archivo /pipelines/PIPELINE-FULL-staging/unit_test.sh y se modificó la línea siguiente, incluyendo en los test el archivo translate.py
```
coverage run --include=src/todoList.py,src/translate.py  test/unit/TestToDo.py
```

A su vez se incluyeron los informes de test estático con el [Plugin Warning Next Generation](https://www.jenkins.io/doc/pipeline/steps/warnings-ng/) en jenkins. Para ello se realizaron cambios en el script /pipelines/PIPELINE-FULL-staging/static_test.sh generando los archivos de salida de flake8 y bandit para ser publicados en jenkins.
```
flake8 --format=pylint src/*.py > flake8.out 
```
```
bandit -r src/*.py -f custom -o bandit.out --msg-template "{relpath}:{line}: [{test_id}] {msg}"
```
![deploytranslate 01](https://github.com/silviaalejandra/todo-list-aws/wiki/images/deploytranslate05.jpg)

> La salida de las pruebas con error se encuentra en los ficheros

> Ejecucion con errores #65 [logs/deployTranslate65.log](https://github.com/silviaalejandra/todo-list-aws/blob/master/logs/deployTranslate65.log)

> Ejecucion sin errores #66 [logs/deployTranslate66.log](https://github.com/silviaalejandra/todo-list-aws/blob/master/logs/deployTranslate66.log)

![deploytranslate 02](https://github.com/silviaalejandra/todo-list-aws/wiki/images/deploytranslate02.jpg)
![deploytranslate 03](https://github.com/silviaalejandra/todo-list-aws/wiki/images/deploytranslate03.jpg)
![deploytranslate 04](https://github.com/silviaalejandra/todo-list-aws/wiki/images/deploytranslate04.jpg)

## Publicacion funcion lambda

Para publicar la funcion lambda se realizaron modificaciones en el archivo template.yaml indicando propiedades y origen
```
TranslateTodoFunction:
    Type: AWS::Serverless::Function 
    Properties:
      CodeUri: src/
      Role: !Sub "arn:aws:iam::${AWS::AccountId}:role/LabRole"
      Handler: translate.lambda_handler
      Runtime: python3.7
      Events:
        Create:
          Type: Api
          Properties:
            Path: /todos/{id}/{language}
            Method: get
```

