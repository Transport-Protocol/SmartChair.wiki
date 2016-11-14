# DebugDataGenerator
Generate random messages with random values, which can commited to [Queue 1](https://github.com/Transport-Protocol/SmartChair/wiki/Protocols-Dataschemes#mq1-sensors---middleware), [Queue2](https://github.com/Transport-Protocol/SmartChair/wiki/Protocols-Dataschemes#mq2-middleware---database) and [database](https://github.com/Transport-Protocol/SmartChair/wiki/Database).
## Usage:
    java DEBUGDATAGENERATOR MODUS [Options]
    or
    java DEBUGDATAGENERATOR [Options] MODUS
    or
    java DEBUGDATAGENERATOR help
    
## Modus:
### raspi:
Push sensormessages into the [Middleware](https://github.com/Transport-Protocol/SmartChair/wiki/Middleware). [Queue 1](https://github.com/Transport-Protocol/SmartChair/wiki/Protocols-Dataschemes#mq1-sensors---middleware), [Middleware](https://github.com/Transport-Protocol/SmartChair/wiki/Middleware), [Queue2](https://github.com/Transport-Protocol/SmartChair/wiki/Protocols-Dataschemes#mq2-middleware---database) and server have to run to get messages to the database. The Debugdatagenerator has to run on the raspi. 

### server:
Push chairmessages into the server. [Queue2](https://github.com/Transport-Protocol/SmartChair/wiki/Protocols-Dataschemes#mq2-middleware---database) and server have to run to get messages to the database. The debugdatagenerator has to run on the server.

### database:
Push data direct into database. No other service is needed (except database). For configuration, edit the properties file.

## Options:
### Delay:
    delay INT
Set the delay between messages in ms. Standardvalue is 1 ms.

### Number of messages:
    numData INT
Set the number of messages. Standardvalue is 10 messages.
### Daemon
    daemon
The DebugDataGenerator runs until it gets killed (CTRL + C)
###Sensortypes
    temperature || pressure || distance || acceleration || gyroscope || microphone || location
Sets the Sensortypes, which will be generated. Can be used in every combination.