# Algemein

Der Game controler lauscht auf Port 6524, Der Port ist in der Conifg der ESP firmware frei konfigurierbar


# Wlan Konfigurierung

Die WLan zugangsdaten können über die USB schnittstellen dirkt am nodeMCU konfiguriert werden:

1. Den nodeMCU direkt mittels USB mit dem Rechner Verbidngen
2. den Taster neben den LEDs Betätigen, gleichzeitig den reset taster des nodeMCU betätigen
3. Der nodeMCU ist nun mit einer Baudrate von 115200 über seine serielle schnittstelle zu ereichen.
4. Das Passwort und die SSID müssen nun wie folgt übertragen werden : "TssidTpassT" wobei T ein beliebiger 8bit wert sein Kann, er dient als Seperatur. T kann etwa 0x00 sein.
5. Den nodeMCU neu starten, Wlan zugang ist nun Konfiguriert  
 

# Schaltplan
Der SChltplan wurde mittels draw.io erstellt, und liegt in for einer grafik und einer XML Datei Vor.


# Protokoll Spezifikation

Es wird Big-Endian verwenden

## Felder

### Version (16Bit)
  Das Höchstwertige bit muss auf 1 gesetzt sein
  der wert der Version ist 0x8001 

### Magic Number ( 16Bit )
  Eine 16 Bit magic Number, der wert muss 0xbaba sein

### SessionID ( 16Bit )
  Höchstweriges bit auf 0,
  Eine gültige session ID ist Größer 0

### PaketID ( 24Bit ) unsigniert
  Identifiziert das Paket, es sollten nicht mehrere Pakete mit der selben ID unterwegs sein,
  Die erste ID ist 0,
  Die folge-ID ist um 1 größer als die vorherige, bei Überlauf wird sie wieder auf 0 gesetzt

### Device ID ( 16Bit )
  Eine ID welche das zu steuernde Device beschreibt

### Fehlercode ( 8Bit)



## Komunikations Ablauf

### Verbindungsaufbau
```
  >>> [ version ] [ Magic Number ]
  <<< [ version ] [ SessionID ]
```

### Datenübertragung
```
 >>> [ SessionID ] [ PaketID ] [ Anzahl der Daten (8bit) ]
        Anzahl*( [ Device ] [ value ( 16bit ) ] )
```
 Fehlerfall:
```
  <<< [ SessionID ] [ PaketID ] [ Fehlercode ] [Anzahl Daten ( 16Bit )]
        Anzahl*([Daten ( 16Bit )])
```

### Session Abbau
```
  >>> [ SessionID ] [ PaketID ] [ 0 (8bit) ]
  <<< [ version ] [ 0 (16 Bit)]
```

# Device Belegung
alle IDs unterhalb von 0x0100 sind für den Joystick reserviert

## Device 0x0001 X-Achse
Ein signierter 16bit Wert, giebt die position auf der X-Achse an, 0 ist neutralstellung

## Device 0x0002 Y-Achse
Ein signierter 16bit Wert, giebt die position auf der Y-Achse an, 0 ist neutralstellung

## Device 0x0003 Button 0 bis 15
Eine 16 Bit bitmap 

## Device 0x0004 Button 16 bis 31
Eine 16 Bit bitmap

# Tastaktur device Belegung
alle IDs zwischen 0x0100(einschließlich) und 0x0200 sind für Die Tastaktur reserviert 

##device 0x01XX Beliebiger ascii wert
Wobei XX der ASCII wert ist, für besondere taste siehe https://www.arduino.cc/en/Reference/KeyboardModifiers
Daten : [ 16bit duration ]
die taste für den ascii code wird duration millisekunden gedrückt, sollte für die tast
e bereits eine duration anliegen, so wird diese aktualisiert.

#Hardware interaction
0x0200(inclusive)- 0x0300
## Device 0x0200 Orange LED
0=aus

!0=an

## Device 0x0201 Green LED
0=aus

!0=an

## Device 0x0202 Red LED
0=aus

!0=an