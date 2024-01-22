This page shows an example of the use of the BOTICA architecture, starting from a [base BOTICA template for Java](https://github.com/migromarj/BOTICA-java-template).

## 1. Creation of a bots definition file

The first step is to create the file that will have defined all the bots that will be launched in the BOTICA environment.

To generate the bots definition file for this usage example easily, it is possible to execute the following command line instruction:

```
mvn exec:java@generate-template -Dexec.args="bots-definition RESTest"
```

This command generates a bots definition file adapted to the [RESTest](https://github.com/isa-group/RESTest) context, with a similar content to the one shown below:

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

You can see a complete description of this file in our [Wiki](https://github.com/migromarj/BOTICA/wiki/Bot-definition-file#example-of-use).

## 2. Creation of Launcher classes for each bot type

It is necessary to create a [Launcher class](https://github.com/migromarj/BOTICA/wiki/Launcher-classes) for each bot type defined in the configuration file. Each of these classes must be inside the package specified inside the _launchersPackage_ variable in the _LaunchBot_ class. In addition, each file containing the Launcher class of a bot type must be named as _\<botType\>Launcher.java_.

In our case, for RESTest, a total of 3 classes must be created: TestCaseGeneratorLauncher.java, TestCaseExecutorLauncher.java, and TestReporterLauncher.java.

If you want to learn more about the content of the Launcher classes, you can consult their associated [Wiki page](https://github.com/migromarj/BOTICA/wiki/Launcher-classes).

### 2.1. _TestCaseGeneratorLauncher.java_ file

The contents of this file are shown below:

```java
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
}
```

### 2.2. _TestCaseExecutorLauncher.java_ file

The contents of this file are shown below:

```java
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
}
```

### 2.3. _TestReporterLauncher.java_ file

The contents of this file are shown below:

```java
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
}
```

## 3. Creation of properties files

To generate the properties files for this usage example easily, it is possible to execute the following command line instruction:

```
mvn exec:java@generate-template -Dexec.args="properties RESTest path/to/store"
```

Once you have executed the command you will see that two files have been generated in the indicated path, _configuration-setup.properties_ and _collector.properties_.

### 3.1. _configuration-setup.properties_ file

Contains the necessary properties for the generation of configuration files. The content of this file after executing the command should be similar to the following extract:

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

For more information on each of these properties, please refer to its respective section in the [Wiki](https://github.com/migromarj/BOTICA/wiki/ConfigurationSetup-class#configurable-properties).

### 3.2. _collector.properties_ file

Contains the necessary properties for launching the Collector bot. The content of this file after executing the command should be similar to the following extract:

```properties
paths.to.observe=/target/allure-results,/target/coverage-data,/target/test-data,/src/main/resources/Examples/Ex4_CBTGeneration/allure_report,/src/main/resources/Examples/Ex5_CBTGeneration/allure_report

local-path.to.copy=tmp/collector
container.name=collector
image.name=dummy
windows.docker.host=tcp://127.0.0.1:2375

initial-delay.to.collect=10
period.to.collect=60
```

For more information on each of these properties, please refer to its respective section in the [Wiki](https://github.com/migromarj/BOTICA/wiki/LaunchCollector-class#configurable-properties).

## 4. Generation of configuration files

Once the configuration file has been created, it is possible to generate all the necessary files for the BOTICA configuration with the following command:

```
mvn exec:java@configuration-setup -Dexec.args="path/to/configuration-setup.properties/file"
```

For more information about the class associated with the generation of configuration files, please refer to its information in the [Wiki](https://github.com/migromarj/BOTICA/wiki/ConfigurationSetup-class).

### 4.1. Bot configuration files

In the path defined in the `bots.properties.path` property, as many files will have been created as bots we have defined. Each of these files is named in the form _\<id of the bot\>.properties_, and with a content similar to the one shown below:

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
    "port": 5671,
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

### 4.3. RabbitMQ server configuration

In the path defined in the `rabbitmq.configuration.path` property, a file will have been created, with a content similar to the one shown below:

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

### 4.4. RabbitMQ ports configuration

In the path defined in the `rabbitmq.ports.configuration.path` property, a file will have been created, with a content similar to the one shown below:

```conf
listeners.tcp.default = 5671
management.tcp.port = 15671
```

The configuration file shown describes the port configuration of the messaging environment:

* The default TCP port for connections to the RabbitMQ server is set to port number 5671.
* The TCP port for the RabbitMQ server management interface is set to port number 15671.

### 4.5. Docker compose

In the path defined in the `docker.compose.path` property, a file will have been created, with a content similar to the one shown below:

```yml
version: '3'

services:
  rabbitmq:
    image: "rabbitmq:3.12-management"
    ports:
      - "5672:5672"
      - "15672:15672"
    environment:
      - RABBITMQ_SERVER_ADDITIONAL_ERL_ARGS=-rabbitmq_management load_definitions "/run/secrets/rabbit_config"
    secrets:
      - rabbit_config
    networks:
      - rabbitmq-network
  gen_4:
    depends_on:
      - rabbitmq
    restart: unless-stopped
    image: bot-ica
    environment:
      - BOT_PROPERTY_FILE_PATH=/app/volume/src/main/resources/ConfigurationFiles/gen_4.properties
    networks:
      - rabbitmq-network
    volumes:
      - botica-volume:/app/volume
  gen_5:
    depends_on:
      - rabbitmq
    restart: unless-stopped
    image: bot-ica
    environment:
      - BOT_PROPERTY_FILE_PATH=/app/volume/src/main/resources/ConfigurationFiles/gen_5.properties
    networks:
      - rabbitmq-network
    volumes:
      - botica-volume:/app/volume
  ex_1:
    depends_on:
      - rabbitmq
    restart: unless-stopped
    image: bot-ica
    environment:
      - BOT_PROPERTY_FILE_PATH=/app/volume/src/main/resources/ConfigurationFiles/ex_1.properties
    networks:
      - rabbitmq-network
    volumes:
      - botica-volume:/app/volume
  ex_2:
    depends_on:
      - rabbitmq
    restart: unless-stopped
    image: bot-ica
    environment:
      - BOT_PROPERTY_FILE_PATH=/app/volume/src/main/resources/ConfigurationFiles/ex_2.properties
    networks:
      - rabbitmq-network
    volumes:
      - botica-volume:/app/volume
  re_1:
    depends_on:
      - rabbitmq
    restart: unless-stopped
    image: bot-ica
    environment:
      - BOT_PROPERTY_FILE_PATH=/app/volume/src/main/resources/ConfigurationFiles/re_1.properties
    networks:
      - rabbitmq-network
    volumes:
      - botica-volume:/app/volume
  re_2:
    depends_on:
      - rabbitmq
    restart: unless-stopped
    image: bot-ica
    environment:
      - BOT_PROPERTY_FILE_PATH=/app/volume/src/main/resources/ConfigurationFiles/re_2.properties
    networks:
      - rabbitmq-network
    volumes:
      - botica-volume:/app/volume

volumes:
  botica-volume:

networks:
  rabbitmq-network:
    driver: bridge

secrets:
  rabbit_config:
    file: ./rabbitmq/definitions.json

```

This configuration file describes a set of Docker elements that are necessary for running the BOTICA environment:

* **Services**:
    * **rabbitmq**: Defines a RabbitMQ service with the image "rabbitmq:3.12-management". It exposes ports 5672 and 15672 for communication and web management interface, respectively. Use the server configuration file referenced above for additional configuration.
    * Each of the other instances of these services represents a **bot**. Each bot depends on the RabbitMQ service, and has its own specific configuration, stored through its corresponding properties file.

* **Volumes**: A volume is created to persist the data required for the application. Each bot uses this volume to access configuration files.

* **Networks**: A network called _rabbitmq-network_ is defined with the bridge controller. All services, including RabbitMQ and bots, are connected to this network to enable communication between them.

* **Secrets**: A secret called _rabbit_config_ is defined that uses a JSON definitions file located in the local directory "./rabbitmq/definitions.json" for additional RabbitMQ configuration.

### 4.6. Dummy Dockerfile

In the path defined in the `dummy.dockerfile.path` property, a file will have been created, with a content similar to the one shown below:

```Dockerfile
FROM alpine:3.18.4

WORKDIR /app

RUN mkdir -p rabbitmq
RUN mkdir -p src/main
RUN mkdir -p src/main/resources

RUN chmod -R 755 /app
```

This file is generated to support the initialization of directories in the volume that will be used by the bots for their correct execution. This creation of directories is carried out through the use of `RUN mkdir`.

### 4.7. BOTICA Dockerfile

In the path defined in the `botica.dockerfile.path` property, a file will have been created, with a content similar to the one shown below:

```Dockerfile
FROM openjdk:11

WORKDIR /app/volume

COPY target/restestica.jar /app/restestica.jar

CMD ["java","-jar","/app/restestica.jar"]
```

This Dockerfile is designed to build an image that will be used to launch the different bots in individual Docker containers, making use of the jar file generated after carrying out the compilation of the project.

### 4.8. Init volume script

In the path defined in the `init.volume.script.path` property, a file will have been created, with a content similar to the one shown below:

```sh
#!/bin/bash

if docker ps -a | grep -q dummy; then
    echo "Removing existing container..."
    docker rm dummy
fi

if docker volume ls | grep -q botica-restest_botica-volume; then
    echo "Removing existing volume..."
    docker volume rm botica-restest_botica-volume
fi

docker container create --name dummy -v botica-restest_botica-volume:/app dummy
docker volume create --name botica-restest_botica-volume

docker cp ./pom.xml dummy:/app/pom.xml
docker cp ./rabbitmq/server-config.json dummy:/app/rabbitmq/server-config.json
docker cp ./src/main/resources/ConfigurationFiles dummy:/app/src/main/resources/ConfigurationFiles

docker cp ./src/main/resources/fuzzing-dictionary.json dummy:/app/src/main/resources
docker cp ./src/main/resources/allure-categories.json dummy:/app/src/main/resources
docker cp ./src/main/resources/Examples dummy:/app/src/main/resources
docker cp ./src/main/resources/config.properties dummy:/app/src/main/resources
docker cp ./target dummy:/app
docker cp ./allure dummy:/app

docker rm dummy
```

The purpose of this Bash script is to clean and initialize the necessary volume to be used by the containers. This file performs 4 key actions:

* **Remove existing container and volume**: It is verified if in our docker environment there is already a _dummy_ container and a volume for the use of BOTICA, in case they exist, they are eliminated.
* **Create container and volume**: A _dummy_ container is created in our docker environment, with a directory mounted on a volume for the use of BOTICA.
* **Copy files to the container**: Several files and directories are copied to the _dummy_ container, specifically to the directory in which the volume is mounted, thus making these files accessible to all bots.
* **Remove the _dummy_ container**: Deletes the _dummy_ container after it has been used to copy the necessary files.

### 4.9. Main BOTICA script

In the path defined in the `main.launch.script` property, a file will have been created, with a content similar to the one shown below:

```sh
#!/bin/bash

echo "Building the image at docker/Dockerfile..."
docker build -t dummy docker

echo "Building the image at ./Dockerfile..."
docker build -t bot-ica .

echo "Starting the data volume..."
chmod +x docker/init-volume.sh
docker/init-volume.sh

echo "Running docker-compose..."
docker-compose -f docker-compose.yml up -d

echo "Script completed successfully."
```

The purpose of this Bash script is to launch the entire BOTICA environment for operation as defined. This file performs 4 key actions:

* Construct the image that will be used for the creation of the _dummy_ container.
* Build the image that will be used for the launching of the different BOTICA bots.
* The Docker volume required for the correct execution of BOTICA is initialized.
* Use the docker-compose file referenced above to launch the different services.

## 5. Launch BOTICA environment

Once all the necessary configuration files have been generated, it is possible to launch the BOTICA environment:

- In case you are using **Windows operating system**, you should run the following maven command at the root of the project:

    ```
    mvn exec:exec@launch-botica-windows
    ```

- If, on the other hand, you are using a **Unix-based system**, you should run the following maven command at the root of the project:

    ```
    mvn exec:exec@launch-botica-unix
    ```

## 6. Launch Collector bot

If with the BOTICA environment running you want to launch the Collector bot, in charge of copying files generated in the container by the bots to a local directory, just execute the following command:

```
mvn exec:java@launch-collector -Dexec.args="path/to/collector.properties/file"
```

For more information about the class associated with the Collector bot launch, please refer to its information in the [Wiki](https://github.com/migromarj/BOTICA/wiki/LaunchCollector-class).