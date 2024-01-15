## BOTICA launch

### Description

The interactions between the different objects involved in the launching of BOTICA are described in detail in the following steps:

1. **User** starts the process by compiling the **source code**.
2. After the **source code** is compiled, the project compilation is returned to the **user** in .jar format.
3. The **user** executes the BOTICA configuration process by invoking the **ConfigurationSetup class**.
4. The **ConfigurationSetup class** generates the files necessary for the execution of the project, so that they are available to the **user**.
5. The **user** runs the **launch script**, which initializes the **Docker volume**.
6. The D**ocker volume** is initialized with the directories required for operations, and the **user** is informed about the successful initialization.
7. Once the **Docker volume** is initialized, the **launch script** proceeds to run the generated **Docker Compose file** to run the defined services (bots).
8. It is confirmed that the services (bots) are running, making use of the shared volume.
9. Once all the contents of the **launch script** have been executed, the **user** is informed that the BOTICA environment is running, indicating that the services (bots) are operational and using the shared volume.

### Sequence diagram

The sequence diagram shown below describes the workflow from the compilation of the source code to the successful execution of the BOTICA environment.

![BOTICA launch sequence diagram](https://raw.githubusercontent.com/migromarj/BOTICA/ffd8d4fb81c76a9a2087f33c8be9d864141e7802/docs/Launch-BOTICA.svg)

## BOTICA shutdown

### Description

The interactions between the different objects involved in the BOTICA shutdown are described in detail in the following steps:

1. The **user** initiates the process by sending a system shutdown request to the **shutdown bot**.
2. The **shutdown bot**, upon receiving the request, sends a system shutdown order to the **RabbitMQ broker**.
3. The **RabbitMQ broker** transmits the system shutdown command to the **bots registered in the system**.
4. **Each defined bot** confirms receipt of the command by sending a "ready" shutdown message to the **RabbitMQ broker**.
5. The **RabbitMQ broker** communicates to the shutdown bot that **all defined bots** are ready for shutdown.
6. The **shutdown bot**, upon confirmation, communicates with the **Collector bot** to send an order to collect and shutdown the system.
7. In the event that all bots respond during the specified timeout period:
    1. The **shutdown bot** proceeds to carry out the system shutdown and disposal of the containers.
    2. The **shutdown bot** informs the **user** about the successful shutdown of the system.
8. In the event that not all bots respond during the specified timeout period:
    1. The **shutdown bot** sends a report to the **user** with all the bots that have not responded.
    2. The **user** must confirm that the **shutdown bot** continues with the system shutdown.
    3. The **shutdown bot** proceeds to carry out the system shutdown and disposal of the containers.
    4. The **shutdown bot** informs the **user** about the successful shutdown of the system.

### Sequence diagram

The sequence diagram shown below describes the workflow of shutting down the system at the user's request, detailing the interactions between the various system components.

![BOTICA shutdown sequence diagram](https://raw.githubusercontent.com/migromarj/BOTICA/176f7c314c8a65ebe4d48aa36fb48fa1f37b8c9e/docs/Shutdown-BOTICA.svg)