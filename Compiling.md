[Grbl_ESP32_R](https://github.com/MetalWorkerTools/Grbl_Esp32_R) can be compiled the same way as [Grbl_ESP32](https://github.com/bdring/Grbl_Esp32).
It is just a matter of downloading the code (Rotary Table branch), selecting RotaryTable.h as machine configuration, compile and upload. 

## Compiling using Visual Studio Code and the platformio plugin:
There is a platformio.ini file for using Visual Studio Code and the platformio plugin. In this file, the "machine configuration to use" is set as a build flag.
`-DMACHINE_FILENAME=RotaryTable.h ;Remove ";" from the beginning of this line and specify the machine file`

The code upload is set to OTA and the host name to upload to is set to RotaryTable.  
`upload_protocol = espota`  
`upload_port = RotaryTable`   
If you want to use the serial interface (needed for the first upload) disable these 2 lines by adding a ; at the beginning of these lines.

For more information: [Grbl_ESP32 WiKi](https://github.com/bdring/Grbl_Esp32/wiki/Compiling-with-PlatformIO)

## Compiling using the arduino IDE:
To compile using the arduino IDE you have to select the machine file name (RotaryTable.h) by changing machine.h

Disable the default machine by adding a ; at the beginning of the line  
`#    include "Machines/test_drive.h"`  

Select RotaryTable.h by adding a line to the definition file  
`// #include "Machines/3axis_v4.h"`  
`#include "Machines/RotaryTable.h"`  

For more information: [Grbl_ESP32 WiKi](https://github.com/bdring/Grbl_Esp32/wiki/Compiling-with-Arduino-IDE)

