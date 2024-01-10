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

### 4.2. Rabbit connection configuration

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

### 4.3. Rabbit server configuration

In the path defined in the **rabbitmq.configuration.path** property, a file will have been created, with a content similar to the one shown below:

```json
{
    "users": [
        {
	    "name": "admin",
	    "password": "testing1",
	    "tags": "administrator"
	},
	{
	    "name": "consumer",
	    "password": "testing1",
	    "tags": ""
	},
	{
            "name": "sender",
	    "password": "testing1",
	    "tags": ""
	}
    ],
    "vhosts": [
	{
	    "name": "/"
	}
    ],
    "permissions": [
	{
	    "user": "admin",
	    "vhost": "/",
	    "configure": ".*",
	    "write": ".*",
	    "read": ".*"
	},
	{
	    "user": "consumer",
	    "vhost": "/",
	    "configure": "",
	    "write": "",
	    "read": ".*"
	},
	{
	    "user": "sender",
	    "vhost": "/",
	    "configure": "",
	    "write": ".*",
	    "read": ""
	}
    ],
    "exchanges": [
	{
	    "name": "restest_exchange",
	    "vhost": "/",
	    "type": "topic",
	    "durable": true,
	    "auto_delete": false,
	    "internal": false,
	    "arguments": {}
	}
    ],
    "queues": [

	{
	    "name": "testCaseGenerator",
	    "vhost": "/",
	    "durable": true,
	    "auto_delete": false,
	    "arguments": {
	        "x-message-ttl": 3600000
	    }
	},

	{
	    "name": "testCaseExecutor",
	    "vhost": "/",
	    "durable": true,
	    "auto_delete": false,
	    "arguments": {
	        "x-message-ttl": 3600000
	    }
	},

	{
	    "name": "testReporter",
	    "vhost": "/",
	    "durable": true,
	    "auto_delete": false,
            "arguments": {
		"x-message-ttl": 3600000
	    }
	},

	{
	    "name": "collector",
	    "vhost": "/",
	    "durable": true,
	    "auto_delete": false,
	    "arguments": {
	        "x-message-ttl": 3600000
	    }
	}

    ],
    "bindings": [

	{
            "source": "restest_exchange",
	    "vhost": "/",
	    "destination": "testCaseGenerator",
	    "destination_type": "queue",
	    "routing_key": "testOraclesGenerated",
	    "arguments": {}
	},

	{
	    "source": "restest_exchange",
	    "vhost": "/",
	    "destination": "testCaseExecutor",
	    "destination_type": "queue",
	    "routing_key": "testCasesGenerated",
	    "arguments": {}
	},

	{
	    "source": "restest_exchange",
	    "vhost": "/",
	    "destination": "testReporter",
	    "destination_type": "queue",
	    "routing_key": "testCasesExecuted",
	    "arguments": {}
	},

        {
	    "source": "restest_exchange",
	    "vhost": "/",
	    "destination": "collector",
	    "destination_type": "queue",
	    "routing_key": "requestToCollector",
	    "arguments": {}
        }

    ]
}
```

The configuration file shown describes the configuration of the messaging environment:

* There are three defined **user profiles**:
    * **admin**: An administrator user with full privileges.
    * **consumer**: A user with permissions to read messages.
    * **sender**: A user with permissions to send messages.
* By default, only one **virtual host** with the name "/" is defined as a virtual host.
* The **permissions** section details the authorizations for users on the virtual host "/", specifying that:
    * User _admin_ has full permissions (configure, write, read).
    * The _consumer_ user only has read permissions.
    * The _sender_ user only has write permissions.
* The **exchanges** configuration introduces a specific exchange named as the value of the _rabbitmq.exchange property_, located on the virtual host "/", with properties such as type, durability, self-deletion, etc.
* Several **queues** are defined according to the number of bot types defined, and an additional one, specific to the bot in charge of collecting data. Each queue has properties such as its name, durability, self-deletion and additional arguments, such as the message lifetime.
* The **bindings** establish the connections between the exchange and the respective queues, specifying for each one the destination queue, the type of binding and the routing key.

## 5. Launch BOTICA environment

## 6. Launch Collector bot
