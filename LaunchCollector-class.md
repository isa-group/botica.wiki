This page talks about the program defined in Java that is responsible for launching a Docker container, collecting data from certain directories within the container, and transferring it to a local directory.

## Configurable properties

The class allows to indicate the path where a configuration file containing the necessary properties for a correct launching of the Data Collector is located. Among the configurable properties are:

* **Paths to observe** (_paths.to.observe_): The paths within the container to be observed and collected must be specified. 
* **Local path to copy** (_local-path.to.copy_): The local path where the data collected from the container will be copied should be provided. 
* **Image name** (_image.name_): The user must provide the name of the Docker image that will be used to create the container. 
* **Container name** (_container.name_): The user must provide the name of the Docker container to be created from the given image.
* **Docker host address for Windows** (_windows.docker.host_): For Windows environments, the user must specify the Docker host address. 
* **Initial delay to collect** (_initial-delay.to.collect_): The user can set the initial delay, in seconds, before the scheduled collection begins. 
* **Period to collect** (_period.to.collect_): Specifies the period, in seconds, between scheduled collection runs.

### Example of the file content

The following is an example of a configuration file, with the properties mentioned above.

```properties
paths.to.observe=/target/allure-results,/target/coverage-data

local-path.to.copy=tmp/collector
container.name=collector
image.name=dummy
windows.docker.host=tcp://127.0.0.1:2375

initial-delay.to.collect=10
period.to.collect=60
```

## Class operation

As already discussed the _LaunchCollector_ class's main purpose is to facilitate the collection of data from specific paths within a Docker container. The following is the general operation followed by the class:

1. **Launch container**: Uses the _CollectorUtils_ class to launch a Docker container specified by the image name (image.name). The container is launched with a shared volume path and a command that keeps the container running.
2. **Scheduled collection start**: Uses the _CollectorUtils_ class to start a scheduled task that performs data collection at regular intervals. The scheduled task is executed with an initial delay (initial-delay.to.collect) and a specific collection period (period.to.collect).
3. **Communication with messaging broker**: It communicates with a RabbitMQ server, in order to receive message collection orders.
4. **Data collection**: During each execution of the scheduled task, the CollectorUtils class copies data from specified paths inside the container to local paths outside the container.
5. **Stopping and deleting the container**: When the application is closed, a hook is used to stop and delete the launched Docker container.