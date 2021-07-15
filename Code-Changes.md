There are a few changes needed to use the macro button feature of [Grbl_ESP32](https://github.com/bdring/Grbl_Esp32) to control [CNCR](https://github.com/MetalWorkerTools/CNCR) by using macro buttons connected to the [Grbl_ESP32_R](https://github.com/MetalWorkerTools/Grbl_Esp32_R) controller.

## Redefining user_defined macro (Custom\UserMacros.cpp)
In [Grbl_ESP32](https://github.com/bdring/Grbl_Esp32), macro buttons are only active when the controller is idle. To control [CNCR](https://github.com/MetalWorkerTools/CNCR), macro buttons have to be active all the time. This is accomplished by redefining user_defined_macro(uint8_t index). The message format is also changed to [MSG:mmmm] (mmmm is the text in the _$User/Macro_ setting). 
For more information read [Grbl_ESP32 Advanced Macros](https://github.com/bdring/Grbl_Esp32/wiki/Macro-Button-Feature#advanced-macros)

## Change macro input pins to NO (Config.h)
In [Grbl_ESP32](https://github.com/bdring/Grbl_Esp32), the control pins are setup as NO pins (as in GRBL), but macro button pins are setup as NC pins. I have changed this to NO because I use NO switches.  
`#define INVERT_CONTROL_PIN_MASK B11111111`  

## Change software debounce (Config.h)
Because in [Grbl_ESP32_R](https://github.com/MetalWorkerTools/Grbl_Esp32_R) macro buttons are enabled when de machine is running, interference can cause false triggers flooding the interface with false messages. To avoid this I have enabled software debounce and set the debounce time to 100 ms.  
`#define ENABLE_CONTROL_SW_DEBOUNCE     // Default disabled. Uncomment to enable.`  
`#define CONTROL_SW_DEBOUNCE_PERIOD 100  // in milliseconds default 32 microseconds`  

