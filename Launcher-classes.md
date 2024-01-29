This page informs about the Launcher classes defined in BOTICA, which are of vital importance in the architecture of a bot system for task automation. In a nutshell, these classes allow users to define the specific execution logic for the different types of bots they have defined.

## Naming convention

In order to maintain a consistent and easily identifiable structure, a specific convention is followed, namely the convention for naming the Launcher class of a bot type is to use the name of the bot type followed by "Launcher". 

In the following example, "CustomBot" is the name of the bot type to which the Launcher class refers.

```java
public class CustomBotLauncher extends AbstractLauncher { 
    // ... 
}
```

Such a convention brings different benefits: 

* **Clear identification**: The naming convention facilitates the quick identification of the Launcher class associated to a specific bot type. 
* **Structural organization**: It helps in the structural organization of the source code, which facilitates the navigation and understanding of the system. 
* **Easy maintenance**: When clear conventions are followed, the maintenance and evolution of the system is easier, since the relationships between classes are evident.

## Basic structure

Each implementation of this class is expected to define the execution logic and the structure of the message to be sent to the broker upon completion of the bot activity. The basic structure of a Launcher class follows a common pattern, which can be seen in the following code extract.

```java
public class CustomBotLauncher extends AbstractLauncher { 

    // Constants for specific message keys or properties
    private static final String PROPERTY_KEY_1 = "propertyKey1";
    private static final String PROPERTY_KEY_2 = "propertyKey2";

    // Constructor receiving required parameters
    public CustomBotLauncher(String keyToPublish, String orderToPublish,
                              Properties botProperties) {
        super(keyToPublish, orderToPublish, botProperties);
    }

    // Main method defining the bot action 
    @Override
    protected void botAction() { 
        // Specific implementation of the bot action
        // Access to properties via botProperties
    }

    // Method to create the message to be sent to the broker
    @Override
    protected JSONObject createMessage() {
        // Creation of the message with bot-specific information
        // Inclusion of key properties
    }
    // Shutdown condition.
    @Override
    protected abstract boolean shutdownCondition(){
        // The shutdown condition of the bot
    }

}
```

Among the key elements found in the code extract, the following are worth mentioning:

* **Constructor**: always receives the publication key, publication order and bot-specific properties as parameters.
* **_botAction()_ method**: Contains the core logic of the action that the bot will perform. The specific task associated to the bot type is implemented here.
* **_createMessage()_ method**: Defines the creation of the message to be sent to the messaging broker upon completion of the bot action. It includes relevant information for the communication, such as specific keys or required data.
* **_shutdownCondition()_ method**: Defines the condition that the bot needs to fulfill to be ready for shutdown. On shutdown command, this condition will be checked in 10 second periods until fulfilled, having to return true once fullfilled. Shutdown can be forced from outside when performing the shutdown process, for more info refer too the LaunchShutdown page of this wiki.

## Access to properties

Each implementation of the Launcher class has access to the properties defined in the bot properties file through the botProperties variable. This allows users to customize and configure the bot action according to their requirements.

## Shutdown asynchronous connection  

Each launcher when launching a bot will create a connection to the rabbitMq broker to the “shutdown_exchange” exchange binding it with a queue named botId +“shutdown.queue” being botId an unique identifier. The exchange name and queue names are reserved names for Botica in the rabbitMq broker and we don’t recommend using them for other purposes. After connecting it will consume this queue asynchronously, waiting for the shutdown trigger.  For more info on shutdown please refer to the LaunchShutdown page of this wiki.