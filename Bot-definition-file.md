This page describes the bot definition file, which provides a structured and configurable framework for specifying different types of bots, each designed to fulfill a specific use case within the system.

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
    

## Example