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
          <!-- Launch shutdown -->
          <execution>
            <id>launch-shutdown</id>
            <goals>
              <goal>java</goal>
            </goals>
            <configuration>
              <mainClass>com.restestica.main.LaunchShutdown</mainClass>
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

On the `configuration-setup.properties` file a series of changes must be applied:

- For the property that defines where the bot definition file is located, we must update the path with respect to the changes made above. Thus, the `bots.definition.path` property will have the value `src/main/java/com/restestica/bots/bots/bots-definition.json`.
- A more descriptive name can be associated to the exchange to be created in RabbitMQ. For example, we can define it to be `restest_exchange`, associating this value to the `rabbitmq.exchange` property.
- It will be important to modify the name of the generated jar file. In our case we will have to assign to the property `jar.file.name` as value `restestica`, since it was the name that we indicated in the pom.xml for the generated jar.
- In order to further customize our execution environment, it is possible to indicate a name for the BOTICA image that will be generated for the launching of the bots. To do so, the `bot-ica` value will be assigned to the `botica.image.name` property.

After making those changes, our properties file should have a content equal to the following:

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

unix.init.volume.script.path=docker/init-volume.sh
windows.init.volume.script.path=docker/init-volume.bat
botica.image.name=bot-ica
unix.main.launch.script=launch_botica.sh
windows.main.launch.script=launch_botica.bat
```

For more information about the _configuration-setup.properties_ file, you can access its associated page on the [Wiki](https://github.com/migromarj/BOTICA/wiki/ConfigurationSetup-class#configurable-properties).

##### 2.4.2. Modification of _collector.properties_

On the `collector.properties` file a series of changes must be applied:

- We must add the paths, from which we want to obtain information, separated by commas, in our case we will have to add to the property `paths.to.observe` the following ones:
    - /target/allure-results
    - /target/coverage-data
    - /target/test-data
    - /src/main/resources/Examples/Ex4_CBTGeneration/allure_report
    - /src/main/resources/Examples/Ex5_CBTGeneration/allure_report

After making those changes, our properties file should have a content equal to the following:

```properties
paths.to.observe=/target/allure-results,/target/coverage-data,/target/test-data,/src/main/resources/Examples/Ex4_CBTGeneration/allure_report,/src/main/resources/Examples/Ex5_CBTGeneration/allure_report

local-path.to.copy=tmp/collector
container.name=collector
image.name=dummy
windows.docker.host=tcp://127.0.0.1:2375

initial-delay.to.collect=10
period.to.collect=60
```

For more information about the _collector.properties_ file, you can access its associated page on the [Wiki](https://github.com/migromarj/BOTICA/wiki/LaunchCollector-class#configurable-properties).

#### 2.5. Removal of _ExampleLauncher.java_ class

It will be necessary to remove the _ExampleLauncher.java_ class, which is located in the path `src/main/java/com/restestica/launchers`, since it will not be used as a starting point for any of the following steps.

## 3. Add files necessary for the correct functioning of RESTest

#### 3.1. _allure_ folder

Create a folder with the name _allure_ in the root directory and insert there the same content that this folder has in [RESTest](https://github.com/isa-group/RESTest/tree/master/allure).

#### 3.2. _Ex4_CBTGeneration_ folder

Create a folder with the name _Ex4_CBTGeneration_ in the path `src/main/resources/Examples/`, and insert in it the same content as the folder referred to in the following [link](https://github.com/migromarj/BOTICA-RESTest/tree/main/src/main/resources/Examples/Ex4_CBTGeneration).

#### 3.3. _Ex5_CBTGeneration_ folder

Create a folder with the name _Ex5_CBTGeneration_ in the path `src/main/resources/Examples/`, and insert in it the same content as the folder referred to in the following [link](https://github.com/migromarj/BOTICA-RESTest/tree/main/src/main/resources/Examples/Ex5_CBTGeneration).

#### 3.4. _allure-categories.json_ file

A file named _allure-categories.json_ must be created in the path `src/main/resources/`, with the following content:

```json
[
    {
	"name": "SEVERITY 3: Status 5XX with valid request",
	"messageRegex": "Status code 5XX with valid request.",
	"matchedStatuses": [
	    "failed"
	]
    },
    {
	"name": "SEVERITY 2: Status 5XX with invalid request",
	"messageRegex": "Status code 5XX with invalid request.*",
	"matchedStatuses": [
	    "failed"
	]
    },
    {
	"name": "SEVERITY 2: Status 5XX",
	"messageRegex": "Status code 5XX.",
	"matchedStatuses": [
	    "failed"
	]
    },
    {
	"name": "WARNING: Status 400 with (possibly) valid request",
	"messageRegex": "This test case's input was \\(possibly\\) correct.*",
	"matchedStatuses": [
	    "failed"
	]
    },
    {
	"name": "SEVERITY 1: Status 2XX with invalid request (inter-parameter dependency violated)",
	"messageRegex": "This faulty test case was expecting a 4XX status code.*inter_parameter_dependency.*",
	"matchedStatuses": [
	    "failed"
	]
    },
    {
	"name": "SEVERITY 1: Status 2XX with invalid request (invalid parameter)",
	"messageRegex": "This faulty test case was expecting a 4XX status code.*(individual_parameter_constraint|invalid_request_body).*",
	"matchedStatuses": [
	    "failed"
	]
    },
    {
	"name": "SEVERITY 1: Disconformity with OAS",
	"messageRegex": "OAS disconformity.*",
	"matchedStatuses": [
	    "failed"
	]
    },
    {
	"name": "Ignored tests",
	"matchedStatuses": [
	    "skipped"
	]
    },
    {
	"name": "Broken tests",
        "matchedStatuses": [
	    "broken"
        ]
    }
]
```

#### 3.5. _config.properties_ file

A file named _config.properties_ must be created in the path `src/main/resources/`, with the following content:

```properties
# =================================
# Basic configuration for RESTest
# =================================

# Path to the directory where RESTest will save the generated test cases
test.target.dir=src/generation/java/restassured

# Experiment name (string used to identify the artefacts generated by RESTest in this execution)
experiment.name=restassured

# Set to true for executing the generated test cases. Set to false for generating test cases only.
experiment.execute=true

# Test case generation strategy (RT: Random Testing, CBT: Combinatorial Testing, ART: Adaptive Random Testing, FT: Fuzzing)
generator=RT

# Number of test cases to be generated per operation
testsperoperation=10

# Number of the class containing the test cases to be generated
testclass.name=RESTestExperiment

# Package name for the generted test class
test.target.package=restest

# Set to true for deleting the previous test cases generated by RESTest
deletepreviousresults=true

# Maximum number of test cases to be generated (-1 for infinite loop)
numtotaltestcases=-1

# Delay between requests in seconds (-1 for no delay)
delay=-1

# Ratio of faulty test cases to generate, due to the violation of an individual constraint (ex. excluding a required parameter).
faulty.ratio=0.1

# Set to true for validating the test cases with OASValidator before executing them
testcases.check=false

# Proxy to use for all requests in format host:port
proxy=null

# =================================
# CONSTRAINT-BASED TESTING (CBT)
# =================================

# Ratio of faulty test cases to generate due to the violation of inter-parameter dependencies
faulty.dependency.ratio=0.5

# Number of requests using the same randomly generated input data
reloadinputdataevery=100

# Number of values used for each parameter when reloading input data
inputdatamaxvalues=1000

# =================================
# ADAPTIVE RANDOM TESTING (ART)
# =================================

# Similarity metric used for measuring the distance among test cases (LEVENSHTEIN: Levenshtein distance, JACCARD: Jaccard index, JARO_WINKLER: Jaro-Winkler distance)
similarity.metric=LEVENSHTEIN

# Number of candidates to be considered for each test case
art.number.candidates=100

# =================================
# LOGGING
# =================================

# Set to true for generating logs
logToFile=false

# Path to the directory where RESTest will save the logs
data.log.dir=target/log

# Name of the file containing the logs
data.log.file=log


# =================
# ALLURE REPORTS
# =================

# Set to true for generating Allure reports
allure.report=true

# Path to the directory where Allure will save test results (used for generating test reports)
allure.results.dir=target/allure-results

# Path to the directory where Allure will save the report
allure.report.dir=target/allure-reports

# Command to execute Allure in Windows
allure.command.windows=allure/bin/allure.bat

# Command to execute Allure in Unix
allure.command.unix=allure/bin/allure

# Path to the file containing the categories for Allure (used to classify the detected failures)
allure.categories.path=src/main/resources/allure-categories.json

# ===================
# COVERAGE REPORTS
# ===================

# Set to true for computing input coverage
coverage.input=false

# Set to true for computing output coverage
coverage.output=false

# Path to the directory where coverage results will be saved (DO NOT OVERWRITE IN USER PROPERTY FILE)
data.coverage.dir=target/coverage-data

# Path to the file containing the input coverage (DO NOT OVERWRITE IN USER PROPERTY FILE)
data.coverage.computation.priori.file=test-coverage-priori

# Path to the file containing the output coverage (DO NOT OVERWRITE IN USER PROPERTY FILE)
data.coverage.computation.posteriori.file=test-coverage-posteriori

# ==================
# CSV STATS REPORTS
# ==================

# Set to true for generating CSV stats
stats.csv=true

# Path to the directory where CSV stats will be generated (DO NOT OVERWRITE IN USER PROPERTY FILE)
data.tests.dir=target/test-data

# Name of the file containing the test cases statistics in CSV format (DO NOT OVERWRITE IN USER PROPERTY FILE)
data.tests.testcases.file=test-cases

# Name of the file containing the test results statistics in CSV format (DO NOT OVERWRITE IN USER PROPERTY FILE)
data.tests.testresults.file=test-results

# Path to the time statistics in CSV format
data.tests.time=time.csv

# =======================================
# TEST OUTPUT VALIDATION IN RESTASSURED
# =====================================

# set to true for validating body outputs
response.body.analysis=true

# set to true for limiting the size of the body to be validated
response.body.limit=true

# Maximum size of the body to be validated (in bytes)
response.body.size=5000000
```

#### 3.6. _fuzzing-dictionary.json_ file

A file named _fuzzing-dictionary.json_ must be created in the path `src/main/resources/`, with the following content:

```json
{
  "common": [
    "null", "", "\\0", "randomString"
  ],
  "string": [
    "one space"
  ],
  "number": [
    -1, 0, 1, 1.1, -2147483648, 2147483648, 4294967296, 9223372036854775808, -9223372036854775808, 18446744073709551616, 340282346638528860000000000000000000000.000001, -340282346638528860000000000000000000000000001, 179769313486231570000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000.000001, -179769313486231570000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000.000001
  ],
  "integer": [
    -1, 0, 1, 1.1, -2147483648, 2147483648, 4294967296, 9223372036854775808, -9223372036854775808, 18446744073709551616
  ],
  "boolean": [
    true, false, 2147483648
  ]
}
```

## 4. Creation of our bots properties file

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

## 5. Creation of our required _Launcher_ classes

For the correct execution of the project it is necessary to create as many _Launcher_ classes as types of bots we have defined. It is important that the name of each of these classes follows the format \<name of the bot type\>Launcher.java, and that they extend from the BOTICA class called _AbstractLauncher_. We will create the different classes in the path `src/main/java/com/restestica/launchers/`.

Before proceeding with the creation of these classes, it is necessary to create the file _PropertyReader.java_ in the path `src/main/java/com/restestica/utils/` to read properties from the RESTest property file, with the following content:

```java
package com.restestica.utils;

import es.us.isa.restest.util.PropertyManager;

public class PropertyReader {

    private PropertyReader() {
    }

    public static String readProperty(String userPropertiesFilePath, String propertyName) {

        // Read property from user property file (if provided)
        String value = PropertyManager.readProperty(userPropertiesFilePath, propertyName);

        // If null, read property from global property file (config.properties)
        if (value == null)
            value = PropertyManager.readProperty(propertyName);

        return value;
    }
}
```

#### 5.1. Creation of _TestCaseGeneratorLauncher_ class

The content of this class should be as shown below:

```java
ackage com.restestica.launchers;

import static es.us.isa.restest.util.FileManager.createDir;

import java.io.FileOutputStream;
import java.io.IOException;
import java.io.ObjectOutputStream;
import java.nio.file.Files;
import java.nio.file.Paths;
import java.util.Collection;
import java.util.Properties;

import org.json.JSONObject;

import com.botica.launchers.AbstractLauncher;
import com.restestica.utils.PropertyReader;

import es.us.isa.restest.generators.*;
import es.us.isa.restest.runners.RESTestLoader;
import es.us.isa.restest.testcases.TestCase;
import es.us.isa.restest.util.RESTestException;
import es.us.isa.restest.writers.restassured.RESTAssuredWriter;

/**
 * This class is a launcher for generating test cases.
 */
public class TestCaseGeneratorLauncher extends AbstractLauncher {

    private static final String BOT_ID_JSON_KEY = "botId";

    private RESTestLoader loader;
    private AbstractTestCaseGenerator absractTestCaseGenerator;
    private String generatorType;
    private String testCasesPath;

    private String propertyFilePath;
    private String botId;

    public TestCaseGeneratorLauncher(String keyToPublish, String orderToPublish, Properties botProperties) {
        super(keyToPublish, orderToPublish, botProperties);

        this.propertyFilePath = botProperties.getProperty("bot.propertyFilePath");
        this.botId = botProperties.getProperty("bot.botId");
    }

    /**
     * Generates test cases based on the specified generator type.
     */
    @Override
    protected void botAction() {
        try {
            RESTestLoader botLoader = new RESTestLoader(this.propertyFilePath);
            this.loader = botLoader;

            String botGeneratorType = PropertyReader.readProperty(this.propertyFilePath, "generator");
            this.generatorType = botGeneratorType;

            AbstractTestCaseGenerator generator = getGenerator(this.loader, this.generatorType);
            this.absractTestCaseGenerator = generator;

            auxBotAction(this.loader, this.absractTestCaseGenerator);
        
        }catch (RESTestException e){
            logger.error("Error launching test generator: {}", this.botId, e);
        }
    }

    @Override
    protected JSONObject createMessage() {
        JSONObject message = new JSONObject();
        message.put("order", this.orderToPublish);
        message.put(BOT_ID_JSON_KEY, this.botId);
        message.put("generatorType", this.generatorType);
        message.put("faultyRatio", this.absractTestCaseGenerator.getFaultyRatio());
        message.put("nTotalFaulty", this.absractTestCaseGenerator.getnFaulty());
        message.put("nTotalNominal", this.absractTestCaseGenerator.getnNominal());
        message.put("maxTriesPerTestCase", this.absractTestCaseGenerator.getMaxTriesPerTestCase());
        message.put("targetDirJava", this.loader.getTargetDirJava());
        message.put("allureReportsPath", this.loader.getAllureReportsPath());
        message.put("experimentName", this.loader.getExperimentName());
        message.put("propertyFilePath", this.propertyFilePath);
        message.put("testCasesPath", this.testCasesPath);

        return message;
    }

    private void auxBotAction(RESTestLoader loader, AbstractTestCaseGenerator generator){
        Collection<TestCase> testCases = null; 
        try{
            testCases = generator.generate();
        } catch (RESTestException e) {
            logger.error("Error generating test cases: {}", e.getMessage());
        }

        String targetDir = loader.getTargetDirJava();
        try {
            Files.createDirectories(Paths.get(targetDir));
        } catch (Exception e) {
            logger.error("Error creating directory: {}", e.getMessage());
        }
        this.testCasesPath = targetDir + "/t.tmp";
        try (FileOutputStream fos = new FileOutputStream(this.testCasesPath);
                ObjectOutputStream oos = new ObjectOutputStream(fos)) {
            oos.writeObject(testCases);
        } catch (IOException e) {
            logger.error("Error writing test cases to file: {}", e.getMessage());
        }

        // Create target directory for test cases if it does not exist
        createDir(loader.getTargetDirJava());

        // Write (RestAssured) test cases
        RESTAssuredWriter writer = (RESTAssuredWriter) loader.createWriter();
        writer.write(testCases);
    }

    private static AbstractTestCaseGenerator getGenerator(RESTestLoader loader, String generatorType) throws RESTestException {
        AbstractTestCaseGenerator generator = null;

        switch (generatorType){
            case "FT":
                generator = (FuzzingTestCaseGenerator) loader.createGenerator();
                break;
            case "RT":
                generator = (RandomTestCaseGenerator) loader.createGenerator();
                break;
            case "CBT":
                generator = (ConstraintBasedTestCaseGenerator) loader.createGenerator();
                break;
            case "ART":
                generator = (ARTestCaseGenerator) loader.createGenerator();
                break;
            default:
                throw new RESTestException("Property 'generator' must be one of 'FT', 'RT', 'CBT' or 'ART'");
        }
        return generator;
    }

    @Override
    protected boolean shutdownCondition() {
        return true;
    }
}
```

The `botAction()` method loads a RESTestLoader, reads the generator type, and initializes the test case generator based on the type. It then takes care of generating test cases using the specified generator and writing them to a file.

The `createMessage()` method creates a JSON object representing the message to be published. This message includes the order, information about the generation parameters and the path where the test cases it has generated are stored.

#### 5.2. Creation of _TestCaseExecutorLauncher_ class

The content of this class should be as shown below:

```java
package com.restestica.launchers;

import static es.us.isa.restest.util.FileManager.createDir;
import static es.us.isa.restest.util.FileManager.deleteDir;

import java.util.Properties;

import org.json.JSONObject;

import com.botica.launchers.AbstractLauncher;
import com.restestica.utils.PropertyReader;

import es.us.isa.restest.runners.RESTestExecutor;

/**
 * This class is a launcher for executing test cases generated by generators.
 */
public class TestCaseExecutorLauncher extends AbstractLauncher{

    private static final String PROPERTY_FILE_PATH_JSON_KEY = "propertyFilePath";
    private static final String TEST_CASES_PATH = "testCasesPath";

    public TestCaseExecutorLauncher(String keyToPublish, String orderToPublish, Properties botProperties) {
        super(keyToPublish, orderToPublish, botProperties);
    }

    /**
     * Executes test cases generated.
     */
    @Override
    protected void botAction() {

        String propertyFilePath = messageData.getString(PROPERTY_FILE_PATH_JSON_KEY);

        RESTestExecutor executor = new RESTestExecutor(propertyFilePath, true);

        // Create directories to store test data extracted from the execution
        String experimentName = PropertyReader.readProperty(propertyFilePath, "experiment.name");

        String testDataDir = PropertyReader.readProperty(propertyFilePath, "data.tests.dir") + "/" + experimentName;
        String coverageDataDir = PropertyReader.readProperty(propertyFilePath, "data.coverage.dir") + "/" + experimentName;
        String allureResultsDir = PropertyReader.readProperty(propertyFilePath, "allure.results.dir") + "/" + experimentName;
        String allureReportDir = PropertyReader.readProperty(propertyFilePath, "allure.report.dir") + "/" + experimentName;

        String deletePreviousResults = PropertyReader.readProperty(propertyFilePath, "deletepreviousresults");
        if (deletePreviousResults != null && Boolean.parseBoolean(deletePreviousResults)) {
            deleteDir(testDataDir);
            deleteDir(coverageDataDir);
            deleteDir(allureResultsDir);
            deleteDir(allureReportDir);
        }

        createDir(testDataDir);
        createDir(coverageDataDir);

        auxBotAction(executor, propertyFilePath);
    }

    private void auxBotAction(RESTestExecutor executor, String propertyFilePath) {
        String allureResultsDirPath = PropertyReader.readProperty(propertyFilePath, "allure.results.dir");
        String experimentName = PropertyReader.readProperty(propertyFilePath, "experiment.name");
        System.setProperty("allure.results.directory", allureResultsDirPath + "/" + experimentName);
        executor.execute();
    }

    @Override
    protected JSONObject createMessage() {

        String propertyFilePath = messageData.getString(PROPERTY_FILE_PATH_JSON_KEY);
        String testCasesPath = messageData.getString(TEST_CASES_PATH);

        JSONObject message = new JSONObject();
        message.put("order", this.orderToPublish);
        message.put(PROPERTY_FILE_PATH_JSON_KEY, propertyFilePath);
        message.put(TEST_CASES_PATH, testCasesPath);

        return message;
    }

    @Override
    protected boolean shutdownCondition() {
        return false;
    }
}
```

The `botAction()` method retrieves the `propertyFilePath` from the message data, creates an instance of RESTestExecutor, and executes the test cases. It also performs operations related to creating directories for storing test data, coverage data, Allure results, and Allure reports.

The `createMessage()` method creates a JSON object representing the message to be published. This message includes the order, the path to the properties file and the path where the test cases are stored.

#### 5.3. Creation of _TestReporterLauncher_ class

The content of this class should be as shown below:

```java
package com.restestica.launchers;

import java.io.FileInputStream;
import java.io.IOException;
import java.io.ObjectInputStream;
import java.util.ArrayList;
import java.util.Collection;
import java.util.List;
import java.util.Properties;

import org.json.JSONObject;

import com.botica.launchers.AbstractLauncher;
import com.restestica.utils.PropertyReader;

import es.us.isa.restest.coverage.CoverageGatherer;
import es.us.isa.restest.coverage.CoverageMeter;
import es.us.isa.restest.reporting.AllureReportManager;
import es.us.isa.restest.reporting.StatsReportManager;
import es.us.isa.restest.runners.RESTestLoader;
import es.us.isa.restest.specification.OpenAPISpecification;
import es.us.isa.restest.testcases.TestCase;
import es.us.isa.restest.util.AllureAuthManager;
import es.us.isa.restest.util.RESTestException;

/**
 * This class is a launcher for generating test reports.
 */
public class TestReporterLauncher extends AbstractLauncher {
    private static final String EXPERIMENT_NAME_PROPERTY = "experiment.name";
    private static final String PROPERTY_FILE_PATH_JSON_KEY = "propertyFilePath";
    private static final String TEST_CASES_PATH = "testCasesPath";

    public TestReporterLauncher(String keyToPublish, String orderToPublish, Properties botProperties) {
        super(keyToPublish, orderToPublish, botProperties);
    }

    /**
     * Generates test reports.
     */
    @Override
    protected void botAction() {
        Collection<TestCase> testCases = new ArrayList<>();

        String propertyFilePath = messageData.getString(PROPERTY_FILE_PATH_JSON_KEY);
        String testCasesPath = messageData.getString(TEST_CASES_PATH);

        try (FileInputStream fis = new FileInputStream(testCasesPath);
                ObjectInputStream ois = new ObjectInputStream(fis)) {
            readTestCasesFromObjectStream(ois, testCases);
        } catch (IOException e) {
            logger.error("Error writing test cases to file: {}", e.getMessage());
        }

        RESTestLoader loader = new RESTestLoader(propertyFilePath, true);
        try{
            loader.createGenerator();
        }catch(RESTestException e){
            logger.error("Error creating generator: {}", e.getMessage());
        }

        String experimentName = PropertyReader.readProperty(propertyFilePath, EXPERIMENT_NAME_PROPERTY);

        AllureReportManager allureReportManager = createAllureReportManager(propertyFilePath);
        StatsReportManager statsReportManager = createStatsReportManager(propertyFilePath);
        
        allureReportManager.generateReport();
        statsReportManager.setTestCases(testCases);
        statsReportManager.generateReport(experimentName, true);
    }

    @Override
    protected JSONObject createMessage() {
        JSONObject message = new JSONObject();
        message.put("order", this.orderToPublish);

        return message;
    }

    private Collection<TestCase> readTestCasesFromObjectStream(ObjectInputStream ois, Collection<TestCase> testCases) throws IOException {
        try {
            Object obj = ois.readObject();
            if (obj instanceof Collection<?>) {
                Collection<?> aux = (Collection<?>) obj;
                for (Object o : aux) {
                    if (o instanceof TestCase) {
                        testCases.add((TestCase) o);
                    }
                }
            }
            return testCases;
        } catch (ClassNotFoundException e) {
            logger.error("Error reading test cases from file: {}", e.getMessage());
            return testCases;
        }
    }

    private static StatsReportManager createStatsReportManager(String propertyFilePath) {

        String experimentName = PropertyReader.readProperty(propertyFilePath, EXPERIMENT_NAME_PROPERTY);
        String testDataDir = PropertyReader.readProperty(propertyFilePath, "data.tests.dir") + "/" + experimentName;
        String coverageDataDir = PropertyReader.readProperty(propertyFilePath, "data.coverage.dir") + "/" + experimentName;
        boolean enableCSVStats = Boolean.parseBoolean(PropertyReader.readProperty(propertyFilePath, "stats.csv"));
        boolean enableInputCoverage = Boolean.parseBoolean(PropertyReader.readProperty(propertyFilePath, "coverage.input"));
        boolean enableOutputCoverage = Boolean.parseBoolean(PropertyReader.readProperty(propertyFilePath, "coverage.output"));
        String OAISpecPath = PropertyReader.readProperty(propertyFilePath, "oas.path");

        OpenAPISpecification spec = new OpenAPISpecification(OAISpecPath);

	CoverageMeter coverageMeter = new CoverageMeter(new CoverageGatherer(spec));

	return new StatsReportManager(testDataDir, coverageDataDir, enableCSVStats, enableInputCoverage,
					enableOutputCoverage, coverageMeter);
    }

    private static AllureReportManager createAllureReportManager(String propertyFilePath) {
		AllureReportManager arm = null;
        String experimentName = PropertyReader.readProperty(propertyFilePath, EXPERIMENT_NAME_PROPERTY);
        String allureResultsDir = PropertyReader.readProperty(propertyFilePath, "allure.results.dir") + "/" + experimentName;
        String allureReportDir = PropertyReader.readProperty(propertyFilePath, "allure.report.dir") + "/" + experimentName;
        String confPath = PropertyReader.readProperty(propertyFilePath, "conf.path");
        String OAISpecPath = PropertyReader.readProperty(propertyFilePath, "oas.path");
		
        //Find auth property names (if any)
        List<String> authProperties = AllureAuthManager.findAuthProperties(new OpenAPISpecification(OAISpecPath), confPath);

        arm = new AllureReportManager(allureResultsDir, allureReportDir, authProperties);
        arm.setEnvironmentProperties(propertyFilePath);
        arm.setHistoryTrend(true);
		
	return arm;
    }

    @Override
    protected boolean shutdownCondition() {
        return true;
    }
}
```

The `botAction()` method reads test cases from the provided object stream (_testCasesPath_) and sets up a RESTestLoader and generator. It also creates instances of AllureReportManager and StatsReportManager for generating Allure and statistics reports, respectively.

For more information about the bot _Launcher_ classes, you can access its associated page on the [Wiki](https://github.com/migromarj/BOTICA/wiki/Launcher-classes).

## 6. Project execution

#### 6.1. Generation of required configuration files

To use the default file located in `src/main/resources/BOTICAConfig/configuration-setup.properties`, run the following maven command at the root of the project:

```
mvn exec:java@configuration-setup
```

#### 6.2. Launch of the BOTICA environment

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

#### 6.3. Launch of the Collector bot

To use the default file located in `src/main/resources/BOTICAConfig/collector.properties`, run the following maven command at the root of the project:

```
mvn exec:java@launch-collector
```

If all the steps have been performed as described, you can see how in the directory `tmp` all the content generated by RESTest during its execution, such as test cases generated over a RESTful web API and the reports generated after the execution of such test cases.