This page explains the Loader classes defined in BOTICA. A class of this type contains a series of attributes that store information related to different BOTICA processes, such as the configuration for the generation of necessary files, the configuration of the bot that is in charge of collecting different data of interest, characteristics of the bots that have been defined to carry out specific tasks, the information for the connection with the RabbitMQ broker, etc. It should be noted that in order to initialize the values they store, each Loader class is built by receiving a file, which is later read, containing the properties of interest for the class together with their values.

## BOTICALoader class

## CollectorLoader class

## Configuration class