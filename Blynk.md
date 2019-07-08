This project uses Blynk for remote control. To aid in configuring Blynk, this documents what each virtual pin does.

## Receive Data [Status Only]

#### V5  - Temperature
#### V41 - DST
#### V43 - TFT Brigtness
#### V31 - Fill Time
#### V33 - Drain Time
#### V35 - Water Fill Sensor

## Send Data [Control] (Value-Range)

#### V1  - Manual LED Enable     (0-1)
#### V10 - Manual LED Red        (0-255)
#### V11 - Manual LED Green      (0-255)
#### V12 - Manual LED Blue       (0-255)
#### V13 - Manual LED White      (0-255)
#### V14 - Manual LED Brightness (0-255)
#### V40 - DST Set               (0-1)
#### V20 - Water Change Trigger  (1)
     Trigger water change and fill.
#### V32 - Fill Time
#### V32 - Drain Time
#### V36 - Manual Water Stage    (0-2)
     0:OFF 1:DRAIN 2:FILL
