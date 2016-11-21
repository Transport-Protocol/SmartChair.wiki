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

## Device 01 X-Achse
Ein signierter 16bit Wert, giebt die position auf der X-Achse an, 0 ist neutralstellung

## Device 02 Y-Achse
Ein signierter 16bit Wert, giebt die position auf der Y-Achse an, 0 ist neutralstellung

## Device 03 Button 0 bis 15
Eine 16 Bit bitmap 

## Device 04 Button 16 bis 31
Eine 16 Bit bitmap

