[CNCR](https://github.com/MetalWorkerTools/CNCR) can response to push messages. In [CNCR](https://github.com/MetalWorkerTools/CNCR) a push message can be bound to a user selectable button. There are global buttons like _Abort_ and buttons for a specific task like _Previous_. The same push message can be bound to several buttons in different tasks. At the receive of a push message, [CNCR](https://github.com/MetalWorkerTools/CNCR) acts as if the corresponding button was pressed.  

In [Grbl_ESP32_R](https://github.com/MetalWorkerTools/Grbl_Esp32_R) there are 4 input pins that can be used for [macro buttons](https://github.com/bdring/Grbl_Esp32/wiki/Macro-Button-Feature). A macro button can be used to send a message (plain text) to the connected (serial, Bluetooth or WiFi) interface. In [Grbl_ESP32_R](https://github.com/MetalWorkerTools/Grbl_Esp32_R) macro button message are send as _[MSG:mmm]_ where _mmm_ is the message bound to the macro button. 

A macro button can be setup like any other setting.  I have used the following 4 commands to setup the 4 macro button messages for my [Grbl_ESP32_R](https://github.com/MetalWorkerTools/Grbl_Esp32_R) controller:  
$User/Macro0=SW0  
$User/Macro1=SW1   
$User/Macro2=SW2   
$User/Macro3=SW3  

This setup uses NO switches. If you use NC switches for the macro buttons, [change the setup](https://github.com/MetalWorkerTools/Grbl_Esp32_R/wiki/Code-Changes#change-macro-input-pins-to-no-configh) 