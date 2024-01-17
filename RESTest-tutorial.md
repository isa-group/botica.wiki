Here you will find a detailed step-by-step guide, with all the necessary resources, so you can create your own test generators and test runners for RESTful web APIs, making use of [RESTest](https://github.com/isa-group/RESTest).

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

The first step is to rename the base path of the project, modifying it from `src/main/java/com/template` to `src/main/java/com/restestica`.

#### 2.2. Modification of the groupId, artifactId and routes defined in the _pom.xml_ file

Since the base path of our project has been modified, it is necessary to make some modifications to the pom.xml file:
* Modify the _groupId_ attribute of `com.template` to `com.restestica`.
* Add RESTest as a [maven dependency](https://mvnrepository.com/artifact/es.us.isa/restest/1.4.0).
* Change the _finalName_ attribute of the plugin that generates the jar artifact from `template` to `restestica`.
* Change the _mainClass_ attribute of the different plugins in the project so that instead of starting with `com.template` it starts with `com.restestica`.

After making the above changes, the pom.xml file will look like this:

```xml
<?xml version="1.0" encoding="UTF-8"?>

<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>

  <groupId>com.restestica</groupId>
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

    <!-- https://mvnrepository.com/artifact/es.us.isa/restest -->
    <dependency>
      <groupId>es.us.isa</groupId>
      <artifactId>restest</artifactId>
      <version>1.4.0</version>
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
                  <mainClass>com.restestica.main.LaunchBot</mainClass>
                  <addDefaultImplementationEntries>true</addDefaultImplementationEntries>
                  <addDefaultSpecificationEntries>true</addDefaultSpecificationEntries>
                </manifest>
              </archive>
              <finalName>restestica</finalName>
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
              <mainClass>com.restestica.main.ConfigurationSetup</mainClass>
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
              <mainClass>com.restestica.main.LaunchCollector</mainClass>
            </configuration>
          </execution>
          <!-- Generate template -->
          <execution>
            <id>generate-template</id>
            <goals>
              <goal>java</goal>
            </goals>
            <configuration>
              <mainClass>com.restestica.main.GenerateBotTemplates</mainClass>
            </configuration>
          </execution>
        </executions>
      </plugin>
    </plugins>
  </build>
</project>
```

#### 2.3. Modification of the defined _Main_ classes

Next, some changes must be made to the classes located in the path `src/main/java/com/restestica/launchers`.

##### 2.3.1. Modification of _ConfigurationSetup.java_

The class package should be changed from package `com.template.main;` to `package com.restestica.main;`.

##### 2.3.2. Modification of _GenerateBotTemplates.java_

The class package should be changed from package `com.template.main;` to `package com.restestica.main;`. In addition, the value of the _BOTS_DEFINITION_PATH_ constant must be changed from `src/main/java/com/template/bots` to `src/main/java/com/restestica/bots`.

##### 2.3.3. Modification of _LaunchBot.java_

The class package should be changed from package `com.template.main;` to `package com.restestica.main;`. In addition, the value of the _launchersPackage_ variable must be changed from `com.template.launchers` to `com.restestica.launchers`.

##### 2.3.3. Modification of _LaunchCollector.java_

The class package should be changed from package `com.template.main;` to `package com.restestica.main;`.

#### 2.4. Modification of the defined _properties_ files

Next, some changes must be made to the files located in the path `src/main/resources/BOTICAConfig`.

##### 2.4.1. Modification of _configuration-setup.properties_

The file `configuration-setup.properties` must be modified so that it has the following content:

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
rabbitmq.ports.configuration.path=rabbitmq/rabbitmq.conf
rabbitmq.connection.path=rabbitmq/server-config.json

docker.compose.path=docker-compose.yml

dummy.dockerfile.path=docker/Dockerfile
botica.dockerfile.path=Dockerfile
jar.file.name=restestica

init.volume.script.path=docker/init-volume.sh
botica.image.name=bot-ica
main.launch.script=launch_botica.sh
```

For more information about the _configuration-setup.properties_ file, you can access its associated page on the [Wiki](https://github.com/migromarj/BOTICA/wiki/ConfigurationSetup-class#configurable-properties).

##### 2.4.2. Modification of _collector.properties_

The file `collector.properties` must be modified so that it has the following content:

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

It will be necessary to remove the _ExampleLauncher.java_ class, which is located in the path `src/main/java/com/restestica/launchers`, since it will not be used as a starting point for any of the following steps.

## 3. Creation of our bots properties file

The file located in the path `src/main/java/com/restestica/bots/bots-definition.json` must be modified so that it has the following content:

```json
[
    {
        "botType": "TestCaseGenerator",
        "dockerImage": "bot-ica",
        "autonomy": {
            "type": "proactive",
            "initialDelay": 60,
            "period": 60
        },
        "keyToPublish": "testCasesGenerated",
        "orderToPublish": "executeTestCases",
        "rabbitOptions": {
            "mainQueue": "testCaseGenerator",
            "bindings": [
                "testOraclesGenerated"
            ],
            "queueByBot": true
        },
        "requiredPaths": [
            "./src/main/resources/Examples",
            "./src/main/resources/config.properties",
            "./src/main/resources/fuzzing-dictionary.json",
            "./target"
        ],
        "bots": [
            {
                "botId": "gen_4",
                "propertyFilePath": "src/main/resources/Examples/Ex4_CBTGeneration/user_config.properties",
                "isPersistent": true,
                "autonomy": {
                    "initialDelay": 120,
                    "period": 120
                }
            },
            {
                "botId": "gen_5",
                "propertyFilePath": "src/main/resources/Examples/Ex5_CBTGeneration/user_config.properties",
                "isPersistent": true
            }
        ]
    },
    {
        "botType": "TestCaseExecutor",
        "dockerImage": "bot-ica",
        "autonomy": {
            "type": "reactive",
            "order": "executeTestCases"
        },
        "keyToPublish": "testCasesExecuted",
        "orderToPublish": "generateTestReport",
        "rabbitOptions": {
            "mainQueue": "testCaseExecutor",
            "bindings": [
                "testCasesGenerated"
            ],
            "queueByBot": false
        },
        "requiredPaths": [
            "./target"
        ],
        "bots": [
            {
                "botId": "ex_1",
                "isPersistent": true
            },
            {
                "botId": "ex_2",
                "isPersistent": true
            }
        ]
    },
    {
        "botType": "TestReporter",
        "dockerImage": "bot-ica",
        "autonomy": {
            "type": "reactive",
            "order": "generateTestReport"
        },
        "keyToPublish": "testReportGenerated",
        "orderToPublish": "test",
        "rabbitOptions": {
            "mainQueue": "testReporter",
            "bindings": [
                "testCasesExecuted"
            ],
            "queueByBot": false
        },
        "requiredPaths": [
            "./allure",
            "./src/main/resources/allure-categories.json",
            "./target"
        ],
        "bots": [
            {
                "botId": "re_1",
                "isPersistent": true
            },
            {
                "botId": "re_2",
                "isPersistent": true
            }
        ]
    }
]
```

For more information about the content of this bots definition file, you can access its associated section on the [Wiki](https://github.com/migromarj/BOTICA/wiki/Bots-definition-file#example-of-use).

## 4. Creation of our required _Launcher_ classes

For the correct execution of the project it is necessary to create as many _Launcher_ classes as types of bots we have defined. It is important that the name of each of these classes follows the format \<name of the bot type\>Launcher.java, and that they extend from the BOTICA class called _AbstractLauncher_. We will create the different classes in the path `src/main/java/com/restestica/launchers/`.

#### 4.1. Creation of _TestCaseGeneratorLauncher_ class

The content of this class should be as shown below:

```java

```

#### 4.2. Creation of _TestCaseExecutorLauncher_ class

The content of this class should be as shown below:

```java

```

#### 4.3. Creation of _TestReporterLauncher_ class

The content of this class should be as shown below:

```java

```

For more information about the bot _Launcher_ classes, you can access its associated page on the [Wiki](https://github.com/migromarj/BOTICA/wiki/Launcher-classes).

## 5. Project execution

#### 5.1. Generation of required configuration files

To use the default file located in `src/main/resources/BOTICAConfig/configuration-setup.properties`, run the following maven command at the root of the project:

```
mvn exec:java@configuration-setup
```

#### 5.2. Launch of the BOTICA environment

In case you are using **Windows operating system**, you should run the following command from Git Bash, at the root of the project:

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

If all the steps have been performed as described, you can see how in the directory `tmp` all the content generated by RESTest during its execution, such as test cases generated over a RESTful web API and the reports generated after the execution of such test cases.