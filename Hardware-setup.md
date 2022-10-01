There's not many parts required. The total cost is probably under $10, depending on where you buy.
I would recommend using an ESP32 over an ESP8266. An ESP8266 would work as well, but an ESP32 has 2 additional hardware UART.
The circuit is powered by the 12V from the inverter. An additional power supply is not needed.
DE and RE on the rs485 module are usually connected to a GPIO to manually switch between sending and receiving. Since we are only receiving we don't have to connect DE and RE (low = receiving).
Make sure to set the pot on the buck converter to 5V **before** wiring it up.

Parts list:
* ESP32 (development board)
* rs485 to TTL module
* DC/DC buck converter (12V to 5V)
* Connector to plug in the inverter (this is supplied with the inverter)


![wiring](https://user-images.githubusercontent.com/106449034/193420608-982ccd6a-a78a-40dc-b6a1-24e21e37a6c2.jpg)
