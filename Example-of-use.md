This page shows an example of the use of the BOTICA architecture, starting from a [base BOTICA template for Java](https://github.com/migromarj/BOTICA-java-template).

## 1. Creation of a [bot definition file](https://github.com/migromarj/BOTICA/wiki/Bot-definition-file)

The first step is to create the file that will have defined all the bots that will be launched in the BOTICA environment.

To generate the bot definition file for this usage example easily, it is possible to execute the following command line instruction:

```
mvn exec:java@generate-template -Dexec.args="bots-definition RESTest"
```

This command generates a bot definition file adapted to the [RESTest](https://github.com/isa-group/RESTest) context.

[...]

## 2. Creation of [Launcher classes](https://github.com/migromarj/BOTICA/wiki/Launcher-classes) for each bot type



## 3. Creation of properties files

To generate the properties files for this usage example easily, it is possible to execute the following command line instruction:

```
mvn exec:java@generate-template -Dexec.args="properties RESTest"
```

## 4. Generation of configuration files

Once the configuration file has been created, it is possible to generate all the necessary files for the BOTICA configuration with the following command:

```
mvn exec:java@configuration-setup
```

### 4.1. Bot configuration files

In the path defined in the **bots.properties.path** property, as many files will have been created as bots we have defined. Each of these files is named in the form _\<id of the bot\>.properties_, and with a content similar to the one shown below:

```properties
bot.isPersistent=true
dockerImage=bot-ica
rabbitOptions.bindings=testCasesGenerated
bot.botId=ex_1
autonomy.type=reactive
botType=TestCaseExecutor
rabbitOptions.queueByBot=false
rabbitOptions.mainQueue=testCaseExecutor
orderToPublish=generateTestReport
keyToPublish=testCasesExecuted
autonomy.order=executeTestCases
```

The example shown contains a number of properties that refer to the bot's own configuration:

* **bot.isPersistent**: Indicates if the bot is persistent.

* **dockerImage**: Indicates the Docker image used for the bot.

* **rabbitOptions.bindings**: Indicates the RabbitMQ bindings from which the bot will be able to receive messages.

* **bot.botId**: Indicates the unique identifier of the bot.

* **autonomy.type**: Indicates the type of autonomy of the bot.

* **botType**: Indicates the name of the bot type.

* **rabbitOptions.queueByBot**: Indicates if a specific queue should be used for each bot.

* **rabbitOptions.mainQueue**: Indicates the name of the main queue of RabbitMQ.

* **orderToPublish**: Indicates the order to include in the message sent to the RabbitMQ broker.

* **keyToPublish**: Indicates the key to use to publish your messages.

* **autonomy.order**: Indicates the order with which the bot will perform its defined actions.

### 4.2. Rabbit server configuration

In the path defined in the **rabbitmq.connection.path** property, a file will have been created, with a content similar to the one shown below:

```json
{
    "username": "admin",
    "password": "testing1",
    "virtualHost": "/",
    "host": "rabbitmq",
    "port": 5672,
    "exchange": "restest_exchange"
}
```

The example shown contains configuration information for a connection to the RabbitMQ broker:

* **username**: Indicates the username used for authentication on the RabbitMQ server.

* **password**: Indicates the password associated with the username for authentication.

* **virtualHost**: Indicates the virtual host to connect to.

* **host**: Indicates the address of the RabbitMQ server to connect to.

* **port**: Indicates the port number used for the connection to the RabbitMQ server.

* **exchange**: Indicates the name of the exchange to be used for communication with RabbitMQ.

## 5. Launch BOTICA environment

## 6. Launch Collector bot
