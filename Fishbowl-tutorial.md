Here you will find a detailed step-by-step guide, with all the necessary resources, so you can create your own automated fishbowl with BOTICA.

## 1. Initial preparation of the environment

#### 1.1. Install BOTICA as a local dependency

Clone or download BOTICA from the [repository](https://github.com/migromarj/BOTICA).

Compile the project by opening a terminal at the root of the project and running the following Maven command to compile and package BOTICA:

```
mvn clean install
```

Install BOTICA in your local Maven repository by running the following maven command in the 'target' folder of the project:

```
mvn install:install-file -Dfile=botica.jar -DgroupId=com.botica -DartifactId=botica -Dversion=0.1.0 -Dpackaging=jar
```

#### 1.2. Create the project using BOTICA template

Create a new repository on GitHub for this tutorial using the [BOTICA template for Java](https://github.com/migromarj/BOTICA-java-template) as a basis.

#### 1.3. Download or clone the project from the created repository

Clone or download the project you just created and open it in your favorite development environment.

## 2. Adaptation of the file structure

#### 2.1. Modification of Java project path name

The first step is to rename the base path of the project, modifying it from `src/main/java/com/template` to `src/main/java/com/fishbowl`.

#### 2.2. Modification of the groupId, artifactId and routes defined in the _pom.xml_ file

Since the base path of our project has been modified, it is necessary to make some modifications to the pom.xml file:
* Modify the _groupId_ attribute of `com.template` to `com.fishbowl`.
* Change the _finalName_ attribute of the plugin that generates the jar artifact from `template` to `fishbowl`.
* Change the _mainClass_ attribute of the different plugins in the project so that instead of starting with `com.template` it starts with `com.fishbowl`.

After making the above changes, the pom.xml file will look like this:

```xml
<?xml version="1.0" encoding="UTF-8"?>

<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>

  <groupId>com.fishbowl</groupId>
  <artifactId>template</artifactId>
  <version>1.0-SNAPSHOT</version>

  <properties>
    <maven.compiler.source>11</maven.compiler.source>
    <maven.compiler.target>11</maven.compiler.target>
  </properties>

  <dependencies>
    <dependency>
      <groupId>com.botica</groupId>
      <artifactId>botica</artifactId>
      <version>0.1.0</version>
    </dependency>

    <!-- https://mvnrepository.com/artifact/org.json/json -->
    <dependency>
      <groupId>org.json</groupId>
      <artifactId>json</artifactId>
      <version>20231013</version>
    </dependency>
    
    <!-- https://mvnrepository.com/artifact/es.us.isa/json-mutator -->
    <dependency>
      <groupId>es.us.isa</groupId>
      <artifactId>json-mutator</artifactId>
      <version>0.0.1</version>
    </dependency>
  </dependencies>

  <build>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-compiler-plugin</artifactId>
        <configuration>
          <source>${maven.compiler.source}</source>
          <target>${maven.compiler.target}</target>
        </configuration>
      </plugin>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-assembly-plugin</artifactId>
        <version>3.3.0</version>
        <executions>
          <execution>
            <id>make-assembly</id>
            <phase>package</phase>
            <goals>
              <goal>single</goal>
            </goals>
            <configuration>
              <archive>
                <manifest>
                  <mainClass>com.fishbowl.main.LaunchBot</mainClass>
                  <addDefaultImplementationEntries>true</addDefaultImplementationEntries>
                  <addDefaultSpecificationEntries>true</addDefaultSpecificationEntries>
                </manifest>
              </archive>
              <finalName>fishbowl</finalName>
              <appendAssemblyId>false</appendAssemblyId>
              <descriptorRefs>
                <descriptorRef>jar-with-dependencies</descriptorRef>
              </descriptorRefs>
            </configuration>
          </execution>
        </executions>
      </plugin>
      <plugin>
        <groupId>org.codehaus.mojo</groupId>
        <artifactId>exec-maven-plugin</artifactId>
        <version>3.1.1</version>
        <executions>
          <!-- Create configuration files -->
          <execution>
            <id>configuration-setup</id>
            <goals>
              <goal>java</goal>
            </goals>
            <configuration>
              <mainClass>com.fishbowl.main.ConfigurationSetup</mainClass>
            </configuration>
          </execution>
          <!-- Launch BOTICA -->
          <execution>
            <id>launch-botica</id>
            <goals>
              <goal>exec</goal>
            </goals>
            <configuration>
              <executable>launch_botica.sh</executable>
            </configuration>
          </execution>
          <!-- Launch collector -->
          <execution>
            <id>launch-collector</id>
            <goals>
              <goal>java</goal>
            </goals>
            <configuration>
              <mainClass>com.fishbowl.main.LaunchCollector</mainClass>
            </configuration>
          </execution>
          <!-- Launch shutdown -->
          <execution>
            <id>launch-shutdown</id>
            <goals>
              <goal>java</goal>
            </goals>
            <configuration>
              <mainClass>com.fishbowl.main.LaunchShutdown</mainClass>
            </configuration>
          </execution>
          <!-- Generate template -->
          <execution>
            <id>generate-template</id>
            <goals>
              <goal>java</goal>
            </goals>
            <configuration>
              <mainClass>com.fishbowl.main.GenerateBotTemplates</mainClass>
            </configuration>
          </execution>
        </executions>
      </plugin>
    </plugins>
  </build>
</project>
```

#### 2.3. Modification of the defined _Main_ classes

Next, some changes must be made to the classes located in the path `src/main/java/com/fishbowl/launchers`.

##### 2.3.1. Modification of _ConfigurationSetup.java_

The class package should be changed from package `com.template.main;` to `package com.fishbowl.main;`.

##### 2.3.2. Modification of _GenerateBotTemplates.java_

The class package should be changed from package `com.template.main;` to `package com.fishbowl.main;`. In addition, the value of the _BOTS_DEFINITION_PATH_ constant must be changed from `src/main/java/com/template/bots` to `src/main/java/com/fishbowl/bots`.

##### 2.3.3. Modification of _LaunchBot.java_

The class package should be changed from package `com.template.main;` to `package com.fishbowl.main;`. In addition, the value of the _launchersPackage_ variable must be changed from `com.template.launchers` to `com.fishbowl.launchers`.

##### 2.3.3. Modification of _LaunchCollector.java_

The class package should be changed from package `com.template.main;` to `package com.fishbowl.main;`.

#### 2.4. Modification of the defined _properties_ files

Next, some changes must be made to the files located in the path `src/main/resources/BOTICAConfig`.

##### 2.4.1. Modification of _configuration-setup.properties_

On the `configuration-setup.properties` file a series of changes must be applied:

- For the property that defines where the bot definition file is located, we must update the path with respect to the changes made above. Thus, the `bots.definition.path` property will have the value `src/main/java/com/fishbowl/bots/bots/bots-definition.json`.
- A more descriptive name can be associated to the exchange to be created in RabbitMQ. For example, we can define it to be `fishbowl_exchange`, associating this value to the `rabbitmq.exchange` property.
- It will be important to modify the name of the generated jar file. In our case we will have to assign to the property `jar.file.name` as value `fishbowl`, since it was the name that we indicated in the pom.xml for the generated jar.
- In order to further customize our execution environment, it is possible to indicate a name for the BOTICA image that will be generated for the launching of the bots. To do so, the `fishbowl` value will be assigned to the `botica.image.name` property.

After making those changes, our properties file should have a content equal to the following:

```properties
bots.definition.path=src/main/java/com/fishbowl/bots/bots-definition.json
bots.properties.path=src/main/resources/ConfigurationFiles/

rabbitmq.username=admin
rabbitmq.password=testing1
rabbitmq.host=rabbitmq
rabbitmq.amqp.port=5671
rabbitmq.ui.port=15671
rabbitmq.exchange=fishbowl_exchange

rabbitmq.configuration.path=rabbitmq/definitions.json
rabbitmq.ports.configuration.path=rabbitmq/rabbitmq.conf
rabbitmq.connection.path=rabbitmq/server-config.json

docker.compose.path=docker-compose.yml

dummy.dockerfile.path=docker/Dockerfile
botica.dockerfile.path=Dockerfile
jar.file.name=fishbowl

unix.init.volume.script.path=docker/init-volume.sh
windows.init.volume.script.path=docker/init-volume.bat
botica.image.name=fishbowl
unix.main.launch.script=launch_botica.sh
windows.main.launch.script=launch_botica.bat
```

For more information about the _configuration-setup.properties_ file, you can access its associated page on the [Wiki](https://github.com/migromarj/BOTICA/wiki/ConfigurationSetup-class#configurable-properties).

##### 2.4.2. Modification of _collector.properties_

On the `collector.properties` file a series of changes must be applied:

- We must add the paths, from which we want to obtain information, separated by commas. In our case it will be only `/src/main/resources/fishbowl`, so it will be enough to associate it with the property `paths.to.observe`.
- The period between each collection will be changed from 60 to 10 seconds, for this purpose the value of the `period.to.collect` property must be set to `10`. 

After making those changes, our properties file should have a content equal to the following:

```properties
paths.to.observe=/src/main/resources/fishbowl

local-path.to.copy=tmp/collector
container.name=collector
image.name=dummy
windows.docker.host=tcp://127.0.0.1:2375

initial-delay.to.collect=10
period.to.collect=10
```

For more information about the _collector.properties_ file, you can access its associated page on the [Wiki](https://github.com/migromarj/BOTICA/wiki/LaunchCollector-class#configurable-properties).

#### 2.5. Removal of _ExampleLauncher.java_ class

It will be necessary to remove the _ExampleLauncher.java_ class, which is located in the path `src/main/java/com/fishbowl/launchers`, since it will not be used as a starting point for any of the following steps.

#### 2.6. Creation of the `src/main/resources/fishbowl` path

It will be necessary to create the path `src/main/resources/fishbowl`, since it will be the destination of the text files that will be generated from the different movements of the fish inside the fish tank.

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

For more information about the bots definition file, you can access its associated page on the [Wiki](https://github.com/migromarj/BOTICA/wiki/Bots-definition-file).

## 4. Creation of our required _Launcher_ classes

For the correct execution of the project it is necessary to create as many _Launcher_ classes as types of bots we have defined. It is important that the name of each of these classes follows the format \<name of the bot type\>Launcher.java, and that they extend from the BOTICA class called _AbstractLauncher_. We will create the different classes in the path `src/main/java/com/fishbowl/launchers/`.

#### 4.1. Creation of _FishLauncher_ class

The content of this class should be as shown below:

```java
package com.fishbowl.launchers;

import java.util.Properties;
import java.util.Random;

import org.json.JSONObject;

import com.botica.launchers.AbstractLauncher;

public class FishLauncher extends AbstractLauncher {
    
    private Random random = new Random();

    public FishLauncher(String keyToPublish, String orderToPublish, Properties botProperties) {
        super(keyToPublish, orderToPublish, botProperties);
    }

    @Override
    protected void botAction() {

        Properties botProperties = getBotProperties();
        Integer fishXPosition = Integer.parseInt(botProperties.getProperty("bot.xPosition"));
        Integer fishYPosition = Integer.parseInt(botProperties.getProperty("bot.yPosition"));

        logger.info("Fish position: ({},{})", fishXPosition, fishYPosition);

        int movement = random.nextInt(8);
        
        switch (movement) {
            case 0:
                if (fishXPosition > 0 && fishYPosition > 0) {
                    fishXPosition = fishXPosition - 1;
                    fishYPosition = fishYPosition - 1;
                }
                break;
            case 1:
                if (fishYPosition > 0) {
                    fishYPosition = fishYPosition - 1;
                }
                break;
            case 2:
                if (fishXPosition < 9 && fishYPosition > 0) {
                    fishXPosition = fishXPosition + 1;
                    fishYPosition = fishYPosition - 1;
                }
                break;
            case 3:
                if (fishXPosition > 0) {
                    fishXPosition = fishXPosition - 1;
                }
                break;
            case 4:
                if (fishXPosition < 9) {
                    fishXPosition = fishXPosition + 1;
                }
                break;
            case 5:
                if (fishXPosition > 0 && fishYPosition < 9) {
                    fishXPosition = fishXPosition - 1;
                    fishYPosition = fishYPosition + 1;
                }
                break;
            case 6:
                if (fishYPosition < 9) {
                    fishYPosition = fishYPosition + 1;
                }
                break;
            case 7:
                if (fishXPosition < 9 && fishYPosition < 9) {
                    fishXPosition = fishXPosition + 1;
                    fishYPosition = fishYPosition + 1;
                }
                break;
            default:
                break;
        }
        botProperties.setProperty("bot.xPosition", fishXPosition.toString());
        botProperties.setProperty("bot.yPosition", fishYPosition.toString());
        setBotProperties(botProperties);
    }

    @Override
    protected JSONObject createMessage() {

        Properties botProperties = getBotProperties();
        String fishSilouette = botProperties.getProperty("bot.fishSilouette");
        Integer fishXPosition = Integer.parseInt(botProperties.getProperty("bot.xPosition"));
        Integer fishYPosition = Integer.parseInt(botProperties.getProperty("bot.yPosition"));
        
        JSONObject message = new JSONObject();
        message.put("order", this.orderToPublish);
        message.put("fishSilouette", fishSilouette);
        message.put("fishXPosition", fishXPosition);
        message.put("fishYPosition", fishYPosition);
        return message;
    }

    @Override
    protected boolean shutdownCondition() {
        return true;
    }
}
```

The `botAction()` method defines the fish action logic. The current coordinates of the fish are obtained from the bot properties and a random number is generated that will determine the type of movement. Depending on the movement, the fish's coordinates are updated within the fish tank boundaries.

The `createMessage()` method creates a JSON object representing the message to be published. This message includes the order, the fish silhouette and its current X and Y coordinates.

#### 4.2. Creation of _FishManagerLauncher_ class

The content of this class should be as shown below:

```java
package com.fishbowl.launchers;

import java.io.FileOutputStream;
import java.io.IOException;
import java.util.Properties;

import org.json.JSONObject;

import com.botica.launchers.AbstractLauncher;
import com.fishbowl.utils.Fishbowl;

public class FishManagerLauncher extends AbstractLauncher {

    private static final String FISH_X_POSITION = "fishXPosition";
    private static final String FISH_Y_POSITION = "fishYPosition";
    private static final String FISH_SILOUETTE = "fishSilouette";

    public FishManagerLauncher(String keyToPublish, String orderToPublish, Properties botProperties) {
        super(keyToPublish, orderToPublish, botProperties);
    }

    @Override
    protected void botAction() {
        String fishSilouette = messageData.getString(FISH_SILOUETTE);
        Integer fishXPosition = messageData.getInt(FISH_X_POSITION);
        Integer fishYPosition = messageData.getInt(FISH_Y_POSITION);

        Integer fishbowlVersion = Integer.parseInt(botProperties.getProperty("bot.fishbowlVersion"));
        String fishbowlChars = botProperties.getProperty("bot.fishbowlState");
        Fishbowl fishbowl = new Fishbowl(fishbowlChars);

        if (fishbowl.getFishSilouette(fishXPosition, fishYPosition).equals("-")) {
            fishbowl.updateFishPosition(fishXPosition, fishYPosition, fishSilouette);
            logger.info("{} fish position updated to ({},{})", fishSilouette, fishXPosition, fishYPosition);
            try (FileOutputStream fos = new FileOutputStream("src/main/resources/fishbowl/v" + fishbowlVersion++ + ".txt")) {
                fos.write(fishbowl.getFishbowl().getBytes());
            } catch (IOException e) {
                logger.error("Error writing the fishbowl in the file", e);
            }
            botProperties.setProperty("bot.fishbowlVersion", String.valueOf(fishbowlVersion++));
            botProperties.setProperty("bot.fishbowlState", fishbowl.getFishbowl());
        }
    }

    @Override
    protected JSONObject createMessage() {
        JSONObject message = new JSONObject();
        return message;
    }

    @Override
    protected boolean shutdownCondition() {
        return false;
    }
}
```

In the `botAction()` method, the information received in the message, which includes the fish silhouette and its X and Y coordinates, is processed. Then, the state of the fishbowl is updated through the _Fishbowl_ class, which manages the representation and manipulation of the fishbowl. If the position is available, the new fishbowl configuration is updated and saved in a text file. In addition, the fishbowl version is updated and the change is recorded in the bot properties.

As can be seen, it is necessary to create an auxiliary class called _Fishbowl.java_ in the path `src/main/java/com/fishbowl/utils`, with the following content:

```java
package com.fishbowl.utils;

public class Fishbowl {

    private String fishbowlState;

    public Fishbowl(String fishbowlState) {
        this.fishbowlState = fishbowlState;
    }

    public String getFishSilouette(Integer x, Integer y){
        String getYString = fishbowlState.split("\n")[y];
        return getYString.substring(x, x+1);
    }

    public void updateFishPosition(Integer x, Integer y, String fishSilouette){
        fishbowlState = fishbowlState.replace(fishSilouette, "-");
        String[] fishbowlLines = fishbowlState.split("\n");
        String getYString = fishbowlLines[y];
        String newYString = getYString.substring(0, x) + fishSilouette + getYString.substring(x+1);
        fishbowlLines[y] = newYString;
        this.fishbowlState = String.join("\n", fishbowlLines);
    }

    public String getFishbowl(){
        return fishbowlState;
    }
}
```

The Fishbowl class is a utility that represents the state of the fishbowl. When initialized with the initial state of the fishbowl, it provides methods to obtain the silhouette of a fish at a specific position, update the position of a fish, and obtain the complete representation of the fishbowl. The information is stored and manipulated in the form of text strings, facilitating the visualization and modification of the fish tank.

For more information about the bot _Launcher_ classes, you can access its associated page on the [Wiki](https://github.com/migromarj/BOTICA/wiki/Launcher-classes).

## 5. Project execution

#### 5.1. Generation of required configuration files

To use the default file located in `src/main/resources/BOTICAConfig/configuration-setup.properties`, run the following maven command at the root of the project:

```
mvn exec:java@configuration-setup
```

#### 5.2. Launch of the BOTICA environment

#### Windows operating system

In case you are using **Windows operating system**, you can run the generated .bat file in the root of your project with the name `launch_botica.bat`.

Alternatively, you can use a defined command that performs the same execution process:

```
mvn exec:exec@launch-botica-windows
```

#### Unix-based system

If, on the other hand, you are using a **Unix-based system**, you can run the generated .sh file in the root of your project with the name `launch_botica.sh`.

Alternatively, you can use a defined command that performs the same execution process:

```
mvn exec:exec@launch-botica-unix
```

#### 5.3. Launch of the Collector bot

To use the default file located in `src/main/resources/BOTICAConfig/collector.properties`, run the following maven command at the root of the project:

```
mvn exec:java@launch-collector
```

If all the steps have been performed as described, you can see how in the directory `tmp/collector/src/main/resources/fishbowl` all the fishbowl status files generated by the manager are being collected.

