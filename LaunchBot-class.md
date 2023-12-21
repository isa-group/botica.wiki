This page shows information about the program defined in Java that has as its main purpose the loading and execution of a bot, serving as an entry point for the configuration and launching of the bot in the environment. Its key functions are:

* **Load bot configuration**: reads the path to the bot properties file from an environment variable or from the first command line argument. It uses BOTICALoader to load the essential bot properties from the specified file.

* **Launcher Configuration**: Obtains important information about the bot, such as type, key and release order, and bot properties, from the Loader. It then creates a Launcher instance based on the bot type and other relevant parameters.

* **Launching the bot**: Depending on the autonomy of the bot (_reactive_ or _proactive_), it establishes a direct connection to RabbitMQ or schedules periodic tasks to connect the bot to RabbitMQ with a defined initial delay and period.