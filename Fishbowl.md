Here you will find a detailed step-by-step guide, with all the necessary resources, so you can create your own automated fishbowl with BOTICA.

## 1. Initial preparation of the environment

#### 1.1. Create the project using BOTICA template



#### 1.2. Download or clone the project from the created repository



## 2. Adaptation of the file structure

#### 2.1. Modification of Java project path name

#### 2.2. Modification of the groupId, artifactId and routes defined in the _pom.xml_ file

#### 2.3. Modification of the defined _Main_ classes

##### 2.3.1. Modification of _ConfigurationSetup.java_

##### 2.3.2. Modification of _GenerateBotTemplates.java_

##### 2.3.3. Modification of _LaunchBot.java_

##### 2.3.3. Modification of _LaunchCollector.java_

#### 2.4. Modification of the defined _properties_ files

##### 2.4.1. Modification of _configuration-setup.properties_

For more information about the _configuration-setup.properties_ file, you can access its associated page on the [Wiki](https://github.com/migromarj/BOTICA/wiki/ConfigurationSetup-class#configurable-properties).

##### 2.4.2. Modification of _collector.properties_

For more information about the _collector.properties_ file, you can access its associated page on the [Wiki](https://github.com/migromarj/BOTICA/wiki/LaunchCollector-class#configurable-properties).

#### 2.5. Removal of _ExampleLauncher.java_ class

## 3. Creation of our bots properties file

The file located in the path `src/main/java/com/fishbowl/bots/bots-definition.json` must be modified so that it has the following content:

```json
[
    {
        "botType": "Fish",
        "dockerImage":"fishbowl",
        "autonomy":{
            "type": "proactive",
            "initialDelay": 30,
            "period": 10
        },
        "keyToPublish": "fishMovement",
        "orderToPublish": "moveFish",
        "rabbitOptions": {
            "mainQueue": "fish",
            "bindings": [
            ],
            "queueByBot": false
        },
        "requiredPaths":[
        ],
        "bots": [
            {
                "botId": "fish_1",
                "isPersistent": true,
                "xPosition": 0,
                "yPosition": 0,
                "fishSilouette": "1"
            },
            {
                "botId": "fish_2",
                "isPersistent": true,
                "xPosition": 5,
                "yPosition": 5,
                "fishSilouette": "2",
                "autonomy": {
                    "period": 20
                }
            }
        ]
    },
    {
        "botType": "FishManager",
        "dockerImage": "fishbowl",
        "autonomy": {
            "type": "reactive",
            "order": "moveFish"
        },
        "keyToPublish": "test",
        "orderToPublish": "test",
        "rabbitOptions": {
            "mainQueue": "fishManager",
            "bindings": ["fishMovement"],
            "queueByBot": false
        },
        "requiredPaths": [
            "./src/main/resources/fishbowl"
        ],
        "bots": [
            {
                "botId": "manager_1",
                "isPersistent": true,
                "fishbowlVersion": "1",
                "fishbowlState": "---------\\n---------\\n---------\\n---------\\n---------\\n---------\\n---------\\n---------\\n---------"
            }
        ]
    }
]
```

With this content we are indicating that our project will have two types of possible bots:

- **Fish**: It represents the individual fish that will be found in the fish tank. Each fish has its own position in the two-dimensional fishbowl environment, determined by X and Y coordinates. The proactive autonomy of the fish involves an initial 30-second time delay before starting their activity, followed by periodic movements every 10 seconds. Communication is established through the posting of messages with the key "fishMovement", used to report fish movement.

- **FishManager**: It plays the role of general fish tank manager. Its reactive autonomy responds to the "moveFish" command, allowing it to coordinate and control the behavior of the fish. The fish manager initializes the fish tank with a specific version and an initial state represented by a text string describing the fish tank layout and its dimensions.

For more information about the bot definition file, you can access its associated page on the [Wiki](https://github.com/migromarj/BOTICA/wiki/Bots-definition-file).

## 4. Creation of our required _Launcher_ classes

For the correct execution of the project it is necessary to create as many _Launcher_ classes as types of bots we have defined. It is important that the name of each of these classes follows the format \<name of the bot type\>Launcher.java.

#### 4.1. Creation of _FishLauncher_ class

#### 4.2. Creation of _FishManagerLauncher_ class

For more information about the bot _Launcher_ classes, you can access its associated page on the [Wiki](https://github.com/migromarj/BOTICA/wiki/Launcher-classes).

## 5. Project execution

#### 5.1. Generation of required configuration files

To use the default file located in `src/main/resources/BOTICAConfig/configuration-setup.properties`, run the following maven command at the root of the project:

```
mvn exec:java@configuration-setup
```

#### 5.2. Launch of the BOTICA environment

In case you are using **Windows operating system**, you should run the following command from Git Bash:

```
sh launch_botica.sh
```

If, on the other hand, you are using a **Unix-based system**, run the following maven command at the root of the project:

```
mvn exec:exec@launch-botica
```

#### 5.3. Launch of the Collector bot

To use the default file located in `src/main/resources/BOTICAConfig/collector.properties`, run the following maven command at the root of the project:

```
mvn exec:java@launch-collector
```