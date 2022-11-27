There's not many parts required. The total cost is probably under $10, depending on where you buy.
I would recommend using an ESP32 over an ESP8266. An ESP8266 would work as well, but an ESP32 has 2 additional hardware UART.
The circuit is powered by the 12V from the inverter. An additional power supply is not needed.
DE and RE are connected to a GPIO in order to make it possible to manually put the module in sending mode in case you would ever want to send data to the inverter. Keep in mind that the module is not able to receive any data from the inverter as long as the module is in sending mode!
Make sure to set the pot on the buck converter to 5V **before** wiring it up (adjust the small screw with a screwdriver and confirm with a multimeter that it outputs 5V).

Parts list:
* ESP32 (development board)
* rs485 to TTL module
* DC/DC buck converter (12V to 5V)
* Connector to plug in the inverter (this is supplied with the inverter)


![wiring](https://user-images.githubusercontent.com/106449034/194697208-86bee6d5-4783-4d08-81a7-565d07a63020.jpg)
