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