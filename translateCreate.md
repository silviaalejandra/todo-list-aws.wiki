# Creacion de la función Translate

## Función Translate

Creacion de la función para traduccion de una entrada en ToDoList al idioma seleccionado identificando de forma automática el idioma origen.
Se utlizaron las funciones de [Amazon Comprehend](https://docs.aws.amazon.com/comprehend/latest/dg/comprehend-dg.pdf) y [Amazon Translate](https://docs.aws.amazon.com/es_es/translate/latest/dg/translate-dg.pdf)

Se utilizó la herramienta logger.info junto con CloudWathc para analizar los herrores durante la creación de la función.
![Translate 01](https://github.com/silviaalejandra/todo-list-aws/wiki/images/translate01.jpg)

**01- Deteccion del lenguaje de entrada del ítem en ToDoLis.**
Se utilizó la función comprehend.detect_dominant_language.
```
source_language = comprehend.detect_dominant_language(
            Text=item['text']
        )
```
Esta función retorna un set de lenguajes detectados en la cadena de testo y un score de cada uno de ellos.
Por ejemplo para la cadena "Learn Serverless test 2" la función retorna dos lenguajes posibles: de y en
```
{'Languages': [{'LanguageCode': 'de', 'Score': 0.15776684880256653}, {'LanguageCode': 'en', 'Score': 0.3843933343887329}], 'ResponseMetadata': {'RequestId': '13a752ad-b96b-41e9-8c63-f784786416a2', 'HTTPStatusCode': 200, 'HTTPHeaders': {'x-amzn-requestid': '13a752ad-b96b-41e9-8c63-f784786416a2', 'content-type': 'application/x-amz-json-1.1', 'content-length': '114', 'date': 'Thu, 20 Jan 2022 23:24:00 GMT'}, 'RetryAttempts': 0}}
```

**02-Traducción**
Se obtiene el lenguaje de mayor score y se lo coloca en la variable thelangcode para servir de input a la función de translate.translate_text
```
result = translate.translate_text(
                    Text=item['text'],
                    SourceLanguageCode=thelangcode,
                    TargetLanguageCode=target_language
                )
```
Y se obtiene como resultado la traduccion de la cadena, para el ejemplo el lenguaje destino es fr
```
{'TranslatedText': 'Apprendre le test Serverless 2', 'SourceLanguageCode': 'en', 'TargetLanguageCode': 'fr', 'ResponseMetadata': {'RequestId': '223d2b36-fbf0-405a-b5f0-88dc9f39d0f5', 'HTTPStatusCode': 200, 'HTTPHeaders': {'x-amzn-requestid': '223d2b36-fbf0-405a-b5f0-88dc9f39d0f5', 'cache-control': 'no-cache', 'content-type': 'application/x-amz-json-1.1', 'content-length': '103', 'date': 'Thu, 20 Jan 2022 23:24:08 GMT'}, 'RetryAttempts': 0}}
```
![Translate 02](https://github.com/silviaalejandra/todo-list-aws/wiki/images/translate02.jpg)