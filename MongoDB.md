# Proceso de instalación de MongoDB:
## Descarga MongoDB:
* ### Ve al sitio web oficial de MongoDB https://www.mongodb.com/try/download/community
## Instala MongoDB:
* ### Sigue las instrucciones de instalación proporcionadas en la documentación oficial de MongoDB para tu sistema operativo específico.
## Configura las variables de entorno:
* ### Asegúrate de que la carpeta bin de MongoDB esté agregada al PATH del sistema.
## Inicia el servidor MongoDB:
* ### Abre una ventana de terminal o símbolo del sistema y ejecuta el comando mongod. Esto iniciará el servidor de MongoDB en tu máquina local.
## Conéctate al servidor:
* ### En otra ventana de terminal o símbolo del sistema, ejecuta el comando mongo. Esto te conectará al servidor de MongoDB.

## Creación de una base de datos en MongoDB:

* ### Una vez que hayas instalado MongoDB y te hayas conectado al servidor, puedes crear una base de datos usando los siguientes pasos:

## Selecciona o crea una base de datos:
* ### En MongoDB, las bases de datos se crean automáticamente cuando se comienza a insertar datos en una colección. No es necesario crear explícitamente una base de datos.
## Crea una colección:
* ### Una colección en MongoDB es similar a una tabla en una base de datos relacional. Puedes crear una colección insertando documentos en ella. Por ejemplo, si deseas crear una colección llamada "tennis_players", simplemente inserta un documento en ella utilizando el método insertOne() o insertMany().

## Inserta documentos en la colección:
* Puedes insertar documentos en la colección usando el método insertOne() para un solo documento o insertMany() para varios documentos a la vez. Cada documento es un objeto JSON que contiene los datos que deseas almacenar.

## Realiza consultas en la base de datos:
* ### Puedes realizar consultas en la base de datos utilizando el lenguaje de consulta de MongoDB (MongoDB Query Language, o MQL). Las consultas te permiten buscar, filtrar y actualizar los datos almacenados en la base de datos.

## Bibliografía:
###  Documentación oficial de MongoDB: https://docs.mongodb.com/
### "MongoDB: The Definitive Guide" de Kristina Chodorow (O'Reilly Media, 2013)
###  "MongoDB in Action" de Kyle Banker, Peter Bakkum, Shaun Verch y Doug Garrett (Manning Publications, 2011)