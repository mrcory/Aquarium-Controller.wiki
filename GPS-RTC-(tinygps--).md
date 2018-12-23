# Keeping time via GPS  
This will the most precise way to keep time for the Arduino. The trade off is that only the MEGA is capable of running this code due to the resources required. (With the correct config, it may just be possible to use.)  

## Setup  
The options for configuring time keeping are located in config.h.  

### config.h  
You must #define the correct time keeper with `#define gpsRtc true`  

You can set the interval that the Arduino will sync with a time keeper in milliseconds with `#define timeToUpdate 5000`  

Set the Serial interface with `#define gpsSerial Serial1`  

Set the Baud rate for the GPS with `#define gpsBaud 9600`
