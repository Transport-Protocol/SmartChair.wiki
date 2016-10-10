# **Middleware**

## Properties File(RaspPi)

__chairId (UUID)__

_Die eindeutige Id des Stuhls um die Daten von mehreren Stuehlen auseinander halten zu koennen_
* __Default-Wert:__ Wird zufaellig generiert, wenn die Id das erste mal gebraucht wird.
* __Beispiel:__ `chairId=d98ed005-80fe-4dd0-9b73-1e22cb4d0a7d`

***

__mqHost (String)__

_Der host name oder die host-IP auf dem die RabbitMq-instanz laeuft._
* __Default-Wert:__ localhost
* __Beispiel:__ `mqHost=localhost`

***

__mqPort (uint16)__

_Der TCP-port auf dem die RabbitMq-instanz laeuft._
* __Default-Wert:__ 5672
* __Beispiel:__ `mqPort=5672`

***

__mqUser (String)__

_Der Benutzername, der fuer die Athentifikation an der RabbitMq benutzt werden soll._
* __Default-Wert:__ guest
* __Beispiel:__ `mqUser=guest`

***

__mqPassw (String)__

_Das Passwort, das fuer die Authentifikation an der RabbitMq benutzt werden soll._
* __Default-Wert:__ guest
* __Beispiel:__ `mqPassw=guest`

#Beispiel datei
mwrp.properties

```
chairId=d98ed005-80fe-4dd0-9b73-1e22cb4d0a7d
mqHost=localhost
mqPort=5672
mqUser=guest
mqPassw=guest
```
