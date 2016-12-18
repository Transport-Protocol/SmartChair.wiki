![Arch](https://github.com/Transport-Protocol/SmartChair/raw/master/docu/middleware/middleware_structure.png)

## Module

### MWRP:
Dieses Modul empfängt die Daten der Sensoren über die MQ1 und verarbeitet diese. Dabei gibt es die Möglichkeiten, die Daten auf einer Gui auszugeben, sie an den Server weiter zu reichen oder diese an den Gamecontroller weiter zu reichen.

### DBConnector:
Dieses Modul empfängt die Daten vom MWRP über die MQ2 und speichert diese in der Datenbank.

### ChatConsumer:
Dieses Modul empfängt die Daten vom MWRP über die MQ2, wertet diese Daten aus, z.B. zu welchem Stuhl sie gehören, und pusht eine ChatMessage in die MQ2. Diese ChatMessages können von Consumern verarbeitet werden (Twitter- oder SlackConsumer) um Nachrichten für Posts zu generieren.

## [Messagequeuenames](https://github.com/Transport-Protocol/SmartChair/wiki/Protocols-Dataschemes#message-queue-names)

## [ConfigurationProperties](https://github.com/Transport-Protocol/SmartChair/wiki/Middleware-Properties)