## Contents
1. [Overview](#overview)
2. [Docker top-level element](#docker-top-level-element)
   1. [host](#host)
3. [Broker top-level element](#broker-top-level-element)
   1. [type](#type)
   2. [RabbitMQ configuration properties](#rabbitmq-configuration-properties)
4. [Bots top-level element](#bots-top-level-element)
5. [Bot type object](#bot-type-object)
   1. [image](#image)
   2. [mount](#mount)
   3. [publish](#publish)
   4. [lifecycle](#lifecycle)
   5. [instances](#instances)
      1. [persistent](#persistent)
      2. [lifecycle](#lifecycle-1)
      3. [environment](#environment)

## Overview
> [!NOTE]
> BOTICA currently supports both YAML and JSON configuration file formats. This page shows the BOTICA configuration file specification in YAML, which is recommended, although a JSON configuration file would follow this same specification.

You can see the full example configuration files here:
* [YAML](../blob/main/botica-director/src/main/resources/config.yml)
* [JSON](../blob/main/botica-director/src/main/resources/config.json)

## Docker top-level element
The top-level `docker` property allows configuring the docker host URI.

### host
`host` specifies the docker URI to connect to for deploying the infrastructure. If missing, the default URI for the running OS is chosen.
```yaml
docker:
  host: "unix:///var/run/docker.sock"
```
Defaults:
 - Unix: `unix:///var/run/docker.sock`
 - Windows: `npipe:////./pipe/docker_engine`

## Broker top-level element
The top-level `broker` property specifies the broker type and configuration to use.

### type
`type` specifies the broker technology to use. The only broker supported currently is `rabbitmq`.
```yaml
broker:
  type: rabbitmq
```
The remaining `broker` properties vary depending on the broker technology selected.
> [!NOTE]
> The broker instance is provided and deployed by BOTICA: your system does not need to have a running broker instance, and the configuration (authentication, port...) doesn't have to (and, in case of `port`, should not) match them.

### RabbitMQ configuration properties
#### username
The username used for the broker authentication.
```yaml
username: "username"
```
#### password
The password used for the broker authentication.
```yaml
password: "password"
```
#### port
The port to expose the provided broker instance to your host system. Defaults to `5672`.
```yaml
port: 5672
```

## Bots top-level element
The top-level `bots` property contains all the bot type objects providing their configurations to launch BOTICA.
```yaml
bots:
  bot-1: {...}
  bot-2: {...}
  bot-3: {...}
```

## Bot type object
### image
The container image of the bot type.
```yaml
bots:
  bot-name:
    image: "container-image"
```

### mount
The list of the directories or files from the host system to mount on the file systems of the containers of the bot type. Every mount element specifies the `source` (on the host file system) and the `target` (on the container file system) of the directory or file. If `source` does not exist on the host file system and `createHostPath` is `true` (defaults to `false`), an empty directory will be created.
```yaml
bots:
  bot-name:
    mount:
      - source: "path/to/host/file.extension"
        target: "path/to/container/file.extension"
      - source: "path/to/host/directory"
        target: "path/to/container/directory"
        createHostPath: true
```

### publish
The publish configuration for the bot type. If your bot type does not publish any messages, you can skip this section.
```yaml
bots:
  bot-name:
    publish:
      key: "publish_key"
      order: "publish_order"
```
#### key
The key of the message that the bot will send after completing its job.
#### order
The order that the bot will execute after completing its job.

### lifecycle
`lifecycle` specifies how the instaces of this bot type will behave: when they will run and how.

#### type
The type of the lifecycle. Supported values:
* `proactive`: the bot will run every `period` seconds after `initialDelay` seconds:
```yaml
bots:
  bot-name:
    lifecycle: 
      type: proactive
      initialDelay: 10 # defaults to 0
      period: 60 # defaults to 1
```
* `reactive`: the bot will run when it receives a message with the given `order` to one of the specified `keys`.
```yaml
bots:
  bot-name:
    lifecycle: 
      type: reactive
      keys: [ "subscribe_key" ]
      order: "subscribe_order"
```

### instances
The instances of this bot type that BOTICA will deploy.
```yaml
bots:
  bot-name:
    instances:
      bot-1:
        persistent: true
        environment:
          - KEY=VALUE
      bot-2:
        persistent: true
        lifecycle:
          type: proactive
          initialDelay: 30
          period: 30
        environment:
          - KEY=VALUE
```
#### persistent
Whether the bot is persistent or not. A persistent bot will not shut down after the execution of its job. Defaults to `true`.
#### lifecycle
Option to override the [lifecycle configuration of the bot's type](#lifecycle).
#### environment
The list of the environment variables to pass to the bot's container.