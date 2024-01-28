This page talks about the program defined in Java that is responsible for sending messages to all bots through the rabbit broker, to do a proper shutdown of the system in which each bot meets its defined condition of shutdown before proceeding.

## Configurable properties

The class allows to indicate the path where a configuration file with the necessary properties for a shutdown. This file will be created when running the configurationSetup class with some default parameters and can be found at " .\src\main\resources\BOTICAConfig\shutdown.properties". The configurable properties are:

* **Bots of the system** (_bots.of.the.system_): List of bots in the system named by their botId defined in the bots-definition.json, don’t edit unless you add bots to the system outside of the definition file.
* **Shutdown command type** (_shutdown.command.type_): The command that will run to stop the system, we support docker-compose down and docker-compose stop being stop the default option.
* **Time to wait** (_time.to.wait_): Time to wait until the shutdown notifies of the bots that are missing response form, time specified in seconds default 10.
* **Shutdown queue** (_shutdown.queue_): The rabbitMq queue where the shutdown will proceed, default shutdown
* **Host** (_host_): the host where the rabbitMq broker container resides, default localhost.

### Example of the file content

The following is an example of a configuration file, with the properties mentioned above.

```
bots.of.the.system=gen_4,gen_5,ex_1,ex_2,re_1,re_2
shutdown.command.type=stop
time.to.wait=10
shutdown.queue=shutdown
host=localhost
```

## Class operation

The LaucnShutdown uses the ShutdownUtils.shutdown() method to proceed with the closing process. For that, the following logical steps are followed:

1.	A message will be sent to the rabbitMq broker to the “shutdown_exchange”, a fanout exchange dedicated to the shutdown process. Every boy has a queue connected to it with an asynchronous connection.
2.	A connection will be established with the same broker to receive the message of the bots that have meet their shutdown condition, and the will be removed from the pending bots list. At the same time, a timer will start to notify the user which bots are still missing and ask if the user wants to procced with shutdown anyway, if the user says no then the timer for asking would re-start.
3.	The closing command, either docker-compose down or stop, will be once the pending bots list is empty or the user forces a shutdown when its asked. This would print the result of the command in the stack and exit the shutdown process.

