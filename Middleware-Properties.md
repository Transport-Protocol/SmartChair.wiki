# **Middleware Properties**

## Properties File(RaspPi)

__chairId (UUID)__

_A unique Id for this chair to distinguish the data from multiple chairs_
* __Default-Value:__ Randomly generated when needed
* __Example:__ `chairId=d98ed005-80fe-4dd0-9b73-1e22cb4d0a7d`

***

__mqHost (String)__

_Host name or host ip the rabbit-mq instance is running on_
* __Default-Value:__ localhost
* __Example:__ `mqHost=localhost`

***

__mqPort (uint16)__

_The TCP-port the rabbit-mq instance is running on_
* __Default-Value:__ 5672
* __Example:__ `mqPort=5672`

***

__mqUser (String)__

_Rabbit-mq username used for authentication_
* __Default-Value:__ guest
* __Example:__ `mqUser=guest`

***

__mqPassw (String)__

_Password for the rabbit-mq user used for authentication_
* __Default-Value:__ guest
* __Example:__ `mqPassw=guest`

#Example file
mwrp.properties

```
chairId=d98ed005-80fe-4dd0-9b73-1e22cb4d0a7d
mqHost=localhost
mqPort=5672
mqUser=guest
mqPassw=guest
```
