This page explains the Loader classes defined in BOTICA. A class of this type contains a series of attributes that store information related to different BOTICA processes, such as the configuration for the generation of necessary files, the configuration of the bot that is in charge of collecting different data of interest, characteristics of the bots that have been defined to carry out specific tasks, the information for the connection with the RabbitMQ broker, etc. It should be noted that in order to initialize the values they store, each Loader class is built by receiving a file, which is later read, containing the properties of interest for the class together with their values.

## Common aspects

This section describes some common aspects that all Loader classes have, such as the constructor, and also explains common methods they share.

### Constructor

The class constructors receive the path to the properties file and a flag to reload those already stored in the Loader, if necessary.

```java
public Loader (String botPropertiesFilePath, boolean reloadBotProperties) {
    // ...
}
```

### _readProperties_ method

This method is in charge of reading the properties of the configuration files and setting values for the attributes defined in the _Loader_ classes.

### _readProperty_ method

The _readProperty_ method is used internally to read specific properties from the configuration files.

## BOTICALoader class

This class plays a fundamental role in the configuration and connection of the different bots to RabbitMQ.

### Class attributes

The class contains a series of attributes that store information related to the configuration and characteristics of the bot, as well as the configuration of RabbitMQ. Among the different attributes we find:

* **botPropertiesFilePath**: Represents the path to the bot's properties file. It indicates the location where the bot's specific configurations can be found.
* **botType**: Stores the bot type. This property identifies the category or classification of the bot within the system.
* **autonomyType**: Indicates the type of autonomy associated to the bot. It can take values such as proactive or reactive, determining the behavior of the bot in terms of initiative and response.
* **order**: Stores the order that indicates the start of the action by a bot in case the associated autonomy is reactive.
* **initialDelay**: Represents the initial delay to start performing the action when the bot operates in proactive mode.
* **period**: Defines the frequency with which the bot will perform scheduled actions after the initial delay.
* **keyToPublish**: Stores the key used to publish messages. This key is relevant in the context of the bot's communication with RabbitMQ.
* **orderToPublish**: Contains the order to be sent in the message. This attribute is used when publishing messages.
* **mainQueue**: Represents the name of the queue in RabbitMQ to which the bot will connect. It indicates the main queue used for communication between the bot and the messaging system.
* **bindings**: It is a list of strings containing the bindings for the RabbitMQ queue.
* **queueByBot**: Indicates if a specific queue should be created for the bot.
* **botProperties**: It is an object of type Properties that stores the specific properties of the bot. It is used to manage additional properties not directly captured by the individual attributes of the class.

### **connectBotToRabbit** method

This method is responsible for connecting the bot to RabbitMQ, configuring the connection and handling exceptions in case of error.

## CollectorLoader class

The class contains a series of attributes that store information related to the configuration and characteristics of the collector bot. Among the different attributes we find:

* **pathsToObserve**: List of paths to be observed and collected within the container.
* **localPathToCopy**: Local path where the data collected from the container will be copied.
* **containerName**: Name of the Docker container to be launched.
* **imageName**: Name of the Docker image that will be used to create the container.
* **windowsDockerHost**: Address of the Docker host to use, specifically for Windows environments.
* **initialDelayToCollect**: Initial delay, in seconds, before the scheduled collection begins.
* **periodToCollect**: Period, in seconds, between scheduled collection runs.

## Configuration class

The class contains a series of attributes that store information related to the generation of files necessary for the correct execution of BOTICA. Among the different attributes we find:

* :
* :
* :
* :
* :