# Joystick Protokoll Spezifikation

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

# Joystick device Belegung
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

##device 0x0100 Beliebiger ascii wert
Daten : [8bit duration] [ 8Bit Ascii wert ]
die taste für den ascii code wird duration millisekunden gedrückt

##device 0x0101 Arrow Up
Daten : [16bit duration] 
Die Taste wird für duration millisekunden gedrückt, ein sollte die taste noch gedrückt sein, so wird der wert überschirben


##device 0x0102 Arrow Right
Daten : [16bit duration] 
Die Taste wird für duration millisekunden gedrückt, ein sollte die taste noch gedrückt sein, so wird der wert überschirben


##device 0x0103 Arrow Down
Daten : [16bit duration] 
Die Taste wird für duration millisekunden gedrückt, ein sollte die taste noch gedrückt sein, so wird der wert überschirben


##device 0x0104 Arrow Left
Daten : [16bit duration] 
Die Taste wird für duration millisekunden gedrückt, ein sollte die taste noch gedrückt sein, so wird der wert überschirben