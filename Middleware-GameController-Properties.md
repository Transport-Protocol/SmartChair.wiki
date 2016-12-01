# **Middleware GameController Properties**

## Properties File(gamecontroller.properties)

__gcHost (String)__

_The game controller's host name_
* __Default-Value:__ 127.0.0.1
* __Example:__ `gcHost=localhost`

***

__gcPort (uint16)__

_The game controller's port the application connects to_
* __Default-Value:__ 6524
* __Example:__ `gcPort=6524`

***

__directionControlsSwThresholdValue (int32)__

_Threshold value used for sideways direction controls. Sensor values delta has to be at least that high to activate a key._

_The bigger the threshold value, the harder it is to press a key. Negative values reverses the controls._
* __Default-Value:__ 150
* __Example:__ `directionControlsSwThresholdValue=150`

***

__directionControlsFbThresholdValue (int32)__

_Threshold value used for forward and backward direction controls. Sensor values delta has to be at least that high to activate a key._

_The bigger the threshold value, the harder it is to press a key._
* __Default-Value:__ 150
* __Example:__ `directionControlsFbThresholdValue=150`

***

__keyForward (String)__

_The keycode (decimal or hexadecimal prepended with '0x') or name of a key for forward movement. _
* __Default-Value:__ ARROW_UP
* __Example:__ 
```
#All three definitions are equal
keyForward=ARROW_UP
keyForward=218
keyForward=0xDA
```

***

__keyBackward (String)__

_The keycode (decimal or hexadecimal prepended with '0x') or name of a key for forward movement. _
* __Default-Value:__ ARROW_UP
* __Example:__ 
```
#All three definitions are equal
keyForward=ARROW_DOWN
keyForward=217
keyForward=0xD9
```

***

__keyLeft (String)__

_The keycode (decimal or hexadecimal prepended with '0x') or name of a key for forward movement. _
* __Default-Value:__ ARROW_LEFT
* __Example:__ 
```
#All three definitions are equal
keyForward=ARROW_LEFT
keyForward=216
keyForward=0xD8
```

***

__keyRight (String)__

_The keycode (decimal or hexadecimal prepended with '0x') or name of a key for forward movement. _
* __Default-Value:__ ARROW_RIGHT
* __Example:__ 
```
#All three definitions are equal
keyForward=ARROW_RIGHT
keyForward=215
keyForward=0xD7
```

***

__keyHop (String)__

_The keycode (decimal or hexadecimal prepended with '0x') or name of a key for forward movement. _
* __Default-Value:__ SPACE
* __Example:__ 
```
#All three definitions are equal
keyForward=SPACE
keyForward=32
keyForward=0x20
```

#Example file
gamcontroller.properties

```
gcHost=localhost
gcPort=6524
directionControlsSwThresholdValue=150
directionControlsFbThresholdValue=150
keyForward=ARROW_UP
keyBackward=ARROW_DOWN
keyLeft=ARROW_LEFT
keyRight=ARROW_RIGHT
keyHop=SPACE
```
