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
}
```