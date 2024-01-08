## BOTICA launch

### Description

The interactions between the different objects involved in the launching of BOTICA are described in detail in the following steps:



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
7. The **Collector bot** confirms receipt of the order by sending a "ready" message to the **shutdown bot**.
8. The **shutdown bot** proceeds to carry out the system shutdown and disposal of the containers.
9. Finally, the **shutdown bot** informs the **user** about the successful shutdown of the system.

### Sequence diagram

The sequence diagram shown below describes the workflow of shutting down the system at the user's request, detailing the interactions between the various system components.

![BOTICA shutdown sequence diagram](https://raw.githubusercontent.com/migromarj/BOTICA/ffd8d4fb81c76a9a2087f33c8be9d864141e7802/docs/Shutdown-BOTICA.svg)