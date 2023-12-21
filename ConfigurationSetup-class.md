This page explains the program defined in Java responsible for performing the initial configuration process for the application, generating different files and configurations necessary for the correct launching of BOTICA.

## Configurable properties

The class allows to indicate the path where a configuration file containing the necessary properties for a correct generation of the files required for the execution of BOTICA is located. Among the configurable properties are:

* **Path to the bot definition file** (_bots.definition.path_): The path to the JSON file containing the bot definition must be provided.
* **Path to store bot properties files** (_bots.properties.path_): Specifies the path where the bot properties files will be generated and stored.
* **RabbitMQ username** (_rabbitmq.username_): Specifies the user name used for the connection to RabbitMQ.
* **RabbitMQ password** (_rabbitmq.password_): Specifies the password used for authentication to RabbitMQ.
* **RabbitMQ host** (_rabbitmq.host_): Specifies the address of the RabbitMQ host to which the application will connect.
* **RabbitMQ port** (_rabbitmq.port_): Specifies the RabbitMQ port to which the application will connect.
* **RabbitMQ exchange** (_rabbitmq.exchange_): Specifies the name of the exchange used in RabbitMQ.
* **Path for RabbitMQ configuration file** (_rabbitmq.configuration.path_): Specifies the path where the RabbitMQ broker configuration file will be stored.
* **Path for RabbitMQ connection file** (_rabbitmq.connection.path_): Specifies the path where the RabbitMQ broker connection file will be stored. 
* **Path for the docker-compose file** (_docker.compose.path_): The path where the docker-compose file used to launch the bots will be generated and stored.
* **Path for a dummy Dockerfile** (_dummy.dockerfile.path_): Specifies the path where a dummy Dockerfile used to create the volume will be stored.
* **Path for the BOTICA Dockerfile** (_botica.dockerfile.path_): Specifies the path where the Dockerfile used to create the BOTICA image will be stored.
* **Name of the generated JAR file** (_jar.file.name_): The name of the JAR file generated once the application is compiled, and used to configure the network and shared volume of the BOTICA bots.
* **Path for the volume initialization script** (_init.volume.script.path_): Specifies the path where the script used to initialize the volume with the necessary data will be stored.
* **BOTICA image name** (_botica.image.name_): The name to be used for the BOTICA image.
* **Path for the main launching script** (_main.launch.script_): The path where the script used to launch the BOTICA bots will be stored.

### Example of the file content

The following is an example of a configuration file, with the properties mentioned above.

```properties
bots.definition.path=src/main/java/com/restestica/bots/bots-definition.json
bots.properties.path=src/main/resources/ConfigurationFiles/

rabbitmq.username=admin
rabbitmq.password=testing1
rabbitmq.host=rabbitmq
rabbitmq.port=5672
rabbitmq.exchange=restest_exchange

rabbitmq.configuration.path=rabbitmq/definitions.json
rabbitmq.connection.path=rabbitmq/server-config.json

docker.compose.path=docker-compose.yml

dummy.dockerfile.path=docker/Dockerfile
botica.dockerfile.path=Dockerfile
jar.file.name=restestica

init.volume.script.path=docker/init-volume.sh
botica.image.name=bot-ica
main.launch.script=launch_botica.sh
```