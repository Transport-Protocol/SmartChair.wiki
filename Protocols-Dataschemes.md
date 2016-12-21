# **Protocols**
This section describes the used protocols between the three core teams.

## **Sensors <-> Middleware**
For the communication we use a JSON formatted string with the following format.

Current Version: 2

```
{
  "version":Integer,
  "timestamp": unix timestamp (milliseconds),
  "sensortype":"String",
  "values":[
    {
      "id":Integer,
      "value":Integer}
  ]
}
```
Valid values:
+ version: Integers beginning with 1 and incremented by 1 with every change.
+ timestamp: unix timestamp (milliseconds)
+ sensor: Several valid types [unit]:
    + pressure [gram]
    + temperature [°C]
    + acceleration [unknown] possible:[deg/s]
    + gyroscope [unknown] possible:[deg]
    + microphone [unknown] possible:[dB]
    + distance [cm]
+ values: Array of entries:
    + id: as an integer beginning with 0
    + value: as an integer

Example:

```
{
   "version":1,
   "timestamp": unix timestamp (milliseconds),
   "sensortype":"pressure",
   "values":[
      {
         "id":0,
         "value":1000
      },
      {
         "id":1,
         "value":1000
      }
   ]
}
```

# **Dataschemes**

## **Message Queue Names**

### **MQ1** Sensors <-> Middleware
__Queues:__

_sg.q.sensor\_values_
* __Durability:__ Durable
* __Auto-Delete:__ False
* __Arguments:__ <none>


__Exchanges:__

_sg.ex.sensor\_values_
* __Type:__ Direct
* __Durability:__ Durable
* __Auto-Delete:__ False
* __Internal:__ False
* __Arguments:__ <none>

__Routing Keys:__

_sg.rk.sensor\_values_
* sg.ex.sensor\_values ➙ sg.q.sensor\_values

### **MQ2** Middleware <-> Database
__Queues:__

_sg.q.ss_
* __Durability:__ Durable
* __Auto-Delete:__ False
* __Arguments:__ <none>


__Exchanges:__

_sg.ex.ss_
* __Type:__ Direct
* __Durability:__ Durable
* __Auto-Delete:__ False
* __Internal:__ False
* __Arguments:__ <none>

__Routing Keys:__

_sg.rk.ss_
* sg.ex.ss ➙ sg.q.ss
