This page explains the program defined in Java responsible for performing the initial configuration process for the application, generating different files and configurations necessary for the correct launching of BOTICA.

## Configurable properties

The class allows to indicate the path where a configuration file containing the necessary properties for a correct generation of the files required for the execution of BOTICA is located. 

> [!WARNING]  
> Be careful with the port selection you define to make use of the AMQP protocol and to access the RabbitMQ user interface. In case you have RabbitMQ installed locally with the default configuration do not make use of port 5672 for the AMQP protocol and port 15672 for accessing the RabbitMQ UI as this may cause conflicts with the launch of BOTICA.

Among the configurable properties are:

* **Path to the bot definition file** (_bots.definition.path_): The path to the JSON file containing the bot definition must be provided.
* **Path to store bot properties files** (_bots.properties.path_): Specifies the path where the bot properties files will be generated and stored.
* **RabbitMQ username** (_rabbitmq.username_): Specifies the user name used for the connection to RabbitMQ.
* **RabbitMQ password** (_rabbitmq.password_): Specifies the password used for authentication to RabbitMQ.
* **RabbitMQ host** (_rabbitmq.host_): Specifies the address of the RabbitMQ host to which the application will connect.
* **RabbitMQ AMQP port** (_rabbitmq.amqp.port_): Specifies the RabbitMQ port to which the application will connect.
* **RabbitMQ UI port** (_rabbitmq.ui.port_): Specifies the RabbitMQ port to which we can connect to access the user interface.
* **RabbitMQ exchange** (_rabbitmq.exchange_): Specifies the name of the exchange used in RabbitMQ.
* **Path for RabbitMQ configuration file** (_rabbitmq.configuration.path_): Specifies the path where the RabbitMQ broker configuration file will be stored.
* **Path for RabbitMQ ports configuration file** (_rabbitmq.ports.configuration.path_): Specifies the path where the RabbitMQ broker ports configuration file will be stored.
* **Path for RabbitMQ connection file** (_rabbitmq.connection.path_): Specifies the path where the RabbitMQ broker connection file will be stored. 
* **Path for the docker-compose file** (_docker.compose.path_): The path where the docker-compose file used to launch the bots will be generated and stored.
* **Path for a dummy Dockerfile** (_dummy.dockerfile.path_): Specifies the path where a dummy Dockerfile used to create the volume will be stored.
* **Path for the BOTICA Dockerfile** (_botica.dockerfile.path_): Specifies the path where the Dockerfile used to create the BOTICA image will be stored.
* **Name of the generated JAR file** (_jar.file.name_): The name of the JAR file generated once the application is compiled, and used to configure the network and shared volume of the BOTICA bots.
* **Path for the unix volume initialization script** (_unix.init.volume.script.path_): Specifies the path where the script used to initialize the volume, in Unix systems, with the necessary data will be stored.
* **Path for the windows volume initialization script** (_windows.init.volume.script.path_): Specifies the path where the script used to initialize the volume, in Windows systems, with the necessary data will be stored.
* **BOTICA image name** (_botica.image.name_): The name to be used for the BOTICA image.
* **Path for the unix main launching script** (_unix.main.launch.script_): The path where the script used to launch the BOTICA bots in Unix systems will be stored.
* **Path for the windows main launching script** (_windows.main.launch.script_): The path where the script used to launch the BOTICA bots in Windows systems will be stored.

### Example of the file content

The following is an example of a configuration file, with the properties mentioned above.

```properties
bots.definition.path=src/main/java/com/restestica/bots/bots-definition.json
bots.properties.path=src/main/resources/ConfigurationFiles/

rabbitmq.username=admin
rabbitmq.password=testing1
rabbitmq.host=rabbitmq
rabbitmq.amqp.port=5671
rabbitmq.ui.port=15671
rabbitmq.exchange=restest_exchange

rabbitmq.configuration.path=rabbitmq/definitions.json
rabbitmq.connection.path=rabbitmq/server-config.json

docker.compose.path=docker-compose.yml

dummy.dockerfile.path=docker/Dockerfile
botica.dockerfile.path=Dockerfile
jar.file.name=restestica

unix.init.volume.script.path=docker/init-volume.sh
windows.init.volume.script.path=docker/init-volume.bat
botica.image.name=bot-ica
unix.main.launch.script=launch_botica.sh
windows.main.launch.script=launch_botica.bat
```

## Class operation

_ConfigurationSetup_ acts as an initialization script that calls several static methods of the CreateConfiguration class to configure and launch a Docker container-based system that communicates using RabbitMQ. Below is a description of each of the methods used:

* <ins>createBotPropertiesFiles method</ins>: 

    * **Input**: _bots.definition.path_, as the path where the bot definition file is located, and _bots.properties.path_, as the path where the properties files of each generated bot will be stored. 
    * **Action**: Reads the bot definitions from the specified file, processes the information, and creates properties files for each bot. 
    * **Result**: Individual property files for each bot, which are generated in the specified location.

* <ins>createRabbitMQConfigFile method</ins>: 

    * **Input**: _rabbitmq.exchange_ and _rabbitmq.configuration.path_ are parameters specifying the name of the RabbitMQ exchange and the path where the broker configuration file will be generated, respectively.
    * **Action**: Creates a JSON configuration file for RabbitMQ with the appropriate settings.
    * **Result**: A RabbitMQ configuration file is generated at the specified location.

* <ins>createRabbitMQPortsConfigurationFile method</ins>: 

    * **Input**: _rabbitmq.ports.configuration.path_, _rabbitmq.amqp.port_, _rabbitmq.ui.port_ are parameters that specify the path where the port configuration file will be generated, the port selected by the user to make use of the AMQP protocol and the port to access the broker UI, respectively.
    * **Action**: Creates a .conf configuration file for the RabbitMQ ports to be used.
    * **Result**: A RabbitMQ ports configuration file is generated at the specified location.

* <ins>createRabbitMQConnectionFile method</ins>: 

    * **Input**: _rabbitmq.connection.path_, specifies the path where to generate the RabbitMQ connection file, and the parameters _rabbitmq.username_, _rabbitmq.password_, _rabbitmq.host_, _rabbitmq.amqp.port_, and _rabbitmq.exchange_ refer to information for the connection to the messaging broker.
    * **Action**: Creates a RabbitMQ connection file with the provided information.
    * **Result**: A RabbitMQ connection file is generated at the specified location.

* <ins>createDockerCompose method</ins>: 

    * **Input**: _docker.compose.path_ is the path where the docker-compose file will be generated. _rabbitmq.ports.configuration.path_, _rabbitmq.connection.path_, _rabbitmq.amqp.port_, _rabbitmq.ui.port_ are parameters that specify the path where the port configuration file will be generated, the path where the broker configuration file will be generated, the port selected by the user to make use of the AMQP protocol and the port to access the broker UI, respectively.
    
    * **Action**: Creates a docker-compose file that defines services for RabbitMQ and for each bot, as well as network and volume configurations.
    * **Result**: A docker-compose file is generated at the specified location.

* <ins>createDummyDockerfile method</ins>: 

    * **Input**: _dummy.dockerfile.path_ is the path where the Dockerfile for the Dummy service will be generated.
    * **Action**: Creates a Dockerfile for the Dummy service with basic configurations.
    * **Result**: A Dockerfile is generated for the Dummy service at the specified location.

* <ins>createBoticaDockerfile method</ins>: 

    * **Input**: _botica.dockerfile.path_ and _jar.file.name_ are parameters that specify the path where the Dockerfile will be generated for launching bots using BOTICA and the name of the bot JAR file, respectively.
    * **Action**: Create a Dockerfile specifically for launching the bots with the necessary configurations to build the Docker image.
    * **Result**: A Dockerfile is generated for launching the bots in the specified location.

* <ins>createUnixInitVolumeScript method</ins>: 

    * **Input**: _unix.init.volume.script.path_ is the path where the volume initialization script will be generated.
    * **Action**: Creates a Bash script to Unix systems that initializes a Docker volume, copying necessary files.
    * **Result**: A volume initialization script is generated at the specified location.

* <ins>createWindowsInitVolumeScript method</ins>: 

    * **Input**: _windows.init.volume.script.path_ is the path where the volume initialization script will be generated.
    * **Action**: Creates a Bash script to Windows systems that initializes a Docker volume, copying necessary files.
    * **Result**: A volume initialization script is generated at the specified location.

* <ins>createUnixMainScript method</ins>: 

    * **Input**: _unix.main.launch.script_, _dummy.dockerfile.path_, _unix.init.volume.script.path_, _docker.compose.path_, _botica.dockerfile.path_, and _botica.image.name_ are parameters that specify the path where the main script will be generated, the path to the Dockerfile Dummy file, the path to the volume initialization script, the path to the docker-compose file, the path to the Dockerfile to create the image that will launch the bots, and the name of that image, respectively.
    * **Action**: Creates a main script to Unix systems that executes steps to build Docker images, start the volume and execute the docker-compose file.
    * **Result**: A main script is generated at the specified location.

* <ins>createWindowsMainScript method</ins>: 

    * **Input**: _unix.main.launch.script_, _dummy.dockerfile.path_, _unix.init.volume.script.path_, _docker.compose.path_, _botica.dockerfile.path_, and _botica.image.name_ are parameters that specify the path where the main script will be generated, the path to the Dockerfile Dummy file, the path to the volume initialization script, the path to the docker-compose file, the path to the Dockerfile to create the image that will launch the bots, and the name of that image, respectively.
    * **Action**: Creates a main script to Windows systems that executes steps to build Docker images, start the volume and execute the docker-compose file.
    * **Result**: A main script is generated at the specified location.