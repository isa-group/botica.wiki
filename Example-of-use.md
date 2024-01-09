This page shows an example of the use of the BOTICA architecture, starting from a [base BOTICA template for Java](https://github.com/migromarj/BOTICA-java-template).

## 1. Creation of a [bot definition file](https://github.com/migromarj/BOTICA/wiki/Bot-definition-file)

The first step is to create the file that will have defined all the bots that will be launched in the BOTICA environment.

To generate the bot definition file for this usage example easily, it is possible to execute the following command line instruction:

```
mvn exec:java@generate-template -Dexec.args="bots-definition RESTest"
```

This command generates a bot definition file adapted to the [RESTest](https://github.com/isa-group/RESTest) context.

[...]

## 2. Creation of [Launcher classes](https://github.com/migromarj/BOTICA/wiki/Launcher-classes) for each bot type



## 3. Creation of configuration files

### 3.1. Creation of configuration properties

### 3.2. Generation of configuration files

## 4. Launch BOTICA environment

## 5. Collect generated files

### 5.1. Creation of collector properties

### 5.2. Launch Collector bot