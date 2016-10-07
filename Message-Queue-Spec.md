#Datenschema Spec

##Message Queue Namen

###MQ1
__Queues:__ 

_sg.q.sensor\_values_
* __Durability:__ Durable
* __Auto-Delete:__ False
* Arguments: <none>


__Exchanges:__

_sg.ex.sensor\_values_
* __Type:__ Direct
* __Durability:__ Durable
* __Auto-Delete:__ False
* __Internal:__ False
* Arguments: <none>

__Routing Keys:__

_sg.rk.sensor\_values_
* sg.ex.sensor\_values ➙ sg.q.sensor\_values

###MQ2