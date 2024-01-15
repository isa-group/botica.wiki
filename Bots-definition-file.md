This page describes the bots definition file, which provides a structured and configurable framework for specifying different types of bots, each designed to fulfill a specific use case within the system.

## Purpose of the definition file

* **Orchestration of automated tasks**: Facilitates the coordination and execution of various automated tasks or specific processes through specialized bots.

* **Modular and scalable configuration**: Allows to easily define and configure different types of bots, facilitating the expansion and adaptation of the system to new use cases or changes in requirements.

* **Workflow management**: Defines specific workflows through interaction between bots, whether for test automation, ETL processes, application deployment, or any other scenario involving automated tasks.

* **Asynchronous communication**: Uses RabbitMQ to establish asynchronous communication between bots, enabling the implementation of distributed systems and scalability of operations.

* **Container independence**: Each bot runs in its own Docker container, providing isolation and portability, which facilitates its deployment in different environments.

## File structure

This file will consist of an array of different bot types, where each bot type will be represented by an object with the following properties:

* **botType**: Defines the name associated with the bot type.
* **dockerImage**: Specifies the Docker image to be used to run the bot.
* **autonomy**: Object that defines the autonomy of the bot. It must include the following properties:
    * **type**: The two supported values are _proactive_ or _reactive_. A _proactive_ bot is one that initiates the interaction independently without waiting for a direct instruction. On the other hand, a _reactive_ bot is one that performs the action only when it receives and processes a direct instruction (_order_).
    * If the bot is **_proactive_**, the following properties must be indicated:
        * **initialDelay**: Waiting time before the bot starts running.
        * **period**: Time interval between executions.
    * In case the bot is **_reactive_**, the following property must be indicated:
        * **order**: Instruction that the bot must receive in the message to execute the defined action.
* **keyToPublish**: Routing key used to publish messages in RabbitMQ when the bot finishes executing its programmed action.
* **orderToPublish**: Instruction to publish in the message when the bot has finished executing a certain action, so that the recipient is aware of what order to carry out.
* **rabbitOptions**: Object that defines the specific messaging configuration for the communication through RabbitMQ. It must include the following properties:
    * **mainQueue**: Name of main queue of the bot type.
    * **bindings**: Array of bindings keys through which the bot will receive the messages, since they will establish the connection between the exchange and the queue/s associated to the bot.
    * **queueByBot**: Indicates whether a specific queue is generated for each bot defined.
* **requiredPaths**: Array of directories that the bot type needs for its correct execution, either to perform operations involving reading or writing.
* **bots**: Array of specific bots under the given type, each with its own configurations.
    * **botId**: Unique identifier of the bot.
    * **isPersistent**: Indicates if the bot is persistent. Non-persistent means a bot that, after performing an action, disconnects from the messaging broker and stops.
    * It should be noted that, in case the bot is of **_proactive_** type, it is allowed to define an **_autonomy_** object, indicating an **_initialDelay_** and period specific to that bot.
    * **Apart from these attributes, the user is allowed to specify the attributes necessary for its use, so that it can access the values defined in the Launcher class associated to the bot type.**

## Example of use

### Context

This section provides an example of a configuration file that aims to make use of BOTICA to carry out different [RESTest](https://github.com/isa-group/RESTest) operations. A total of three possible types of bots are defined, explained below.

#### Test case generator bots

Test generator bots, such as the "TestCaseGenerator" type in the context of the RESTest project, are primarily intended to automate the process of creating and generating test cases for RESTful web APIs. These bots operate proactively, initiating interaction independently at regular intervals. Their role is vital in development and testing environments, as they are responsible for producing test case sets automatically, reducing manual overhead and speeding up the development cycle. By being configured to generate specific scenarios, these bots can simulate various usage situations, input data, and boundary conditions, enabling comprehensive test coverage. Furthermore, being persistent, they can remain active and respond to changes in the application on an ongoing basis, thus contributing to the efficiency and reliability of the testing process in software development. We proceed to show the json object that allows us to describe the behavior associated with these bots.

```json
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
}
```

The Docker image associated with the bot is specified, which in this case is "bot-ica". In addition, the bot is set to operate "proactively", meaning that it initiates the interaction independently. An initial delay of 60 seconds is defined before the bot starts executing, and an execution interval of 60 seconds between each execution.

As for message publishing, the "testCasesGenerated" key is used, and the "executeTestCases" instruction is embedded in the message when the bot has completed an action. The RabbitMQ configuration includes specifying the main queue as "testCaseGenerator", with a single _binding key_ named "testOraclesGenerated". In addition, it is indicated that a specific queue will be generated for each bot defined under this type.

A set of directories required for proper bot operation is provided, including paths such as "./src/main/main/resources/Examples", "./src/main/resources/config.properties", "./src/main/resources/fuzzing-dictionary.json", and "./target".

The snippet also includes the detailed configuration of specific bots under the "TestCaseGenerator" type. Two individual bots, identified as "gen_4" and "gen_5", are defined with their own unique identifiers, property file paths, persistence flags, and, in the case of "gen_4", with additional autonomy including an initial delay of 120 seconds and an execution interval of 120 seconds.

#### Test case executor bots

Test executor bots, such as the "TestCaseExecutor" type within the RESTest project, play a crucial role in automating the software testing process. Their main purpose is to efficiently execute test cases previously generated by other system components, such as test generator bots. Being persistent, these bots can remain active and ready to receive new instructions, thus contributing to the continuous automation of the testing process. Their role is essential to ensure a consistent and repeatable execution of test cases, leading to a faster and more efficient evaluation of the quality of the software under development. We proceed to show the json object that allows us to describe the behavior associated with these bots.

```json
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
}
```

The bot is associated with the Docker "bot-ica" image. Unlike a proactive test generator bot, this bot has a "reactive" approach. Its action is triggered by receiving a specific instruction, in this case, the "executeTestCases" command.

When this bot completes its action, it publishes messages using the "testCasesExecuted" key, and the "generateTestReport" instruction is included in these messages to indicate the action performed. The RabbitMQ configuration includes a main queue named "testCaseExecutor" and a single binding key named "testCasesGenerated". In this case, no specific queue is generated for each bot, since "queueByBot" is set to false.

The bot requires access to a specific directory, indicated by "./target". In addition, two specific bots are defined under this type, identified as "ex_1" and "ex_2". Both bots are persistent, which implies that they remain connected to the messenger even after completing an action.

#### Test report generator bots

Test report generator bots, exemplified by the "TestReporter" type within the RESTest project, serve an essential purpose in the software development lifecycle. Their central purpose is to automate the generation of detailed reports on the results of tests performed on the system. Together, the reporting bots contribute significantly to the accurate and automated documentation of test results, providing a clear and understandable view of the state of the software under development. We proceed to show the json object that allows us to describe the behavior associated with these bots.

```json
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
```

This bot, associated with the Docker image "bot-ica", operates in a "reactive" mode, meaning that it performs its actions in response to a specific instruction. The action is triggered by the "generateTestReport" command. When the bot completes its task, it publishes messages using the "testReportGenerated" key, and the instruction "test" is included in these messages to indicate the action performed.

The RabbitMQ configuration includes a main queue named "testReporter" and a single binding key named "testCasesExecuted". As above, "queueByBot" is set to false, which implies that no specific queue is generated for each bot under this type.

The bot requires access to several specific directories for proper execution, indicated by "./allure", "./src/main/resources/allure-categories.json", and "./target". These directories are essential for test report generation and storage operations.

Two specific bots, identified as "re_1" and "re_2", are defined under this type. Both bots are persistent, suggesting that they are expected to remain connected to the messenger even after completing an action.

### Code

The following shows how the content of the bots definition file should look like if you would like to use the three bots previously defined in BOTICA.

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