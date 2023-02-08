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

Alternatively you can use the gerber file to order a pcb
In this case you will need some specific breakout-boards that fit the dimensions and pinout.

The Parts list looks as follows:
* pcb (order the gerber file at for instance jlcpcb or pcbway)
* ESP32 Dev kit c with 38 pins ([example](https://www.amazon.de/AZDelivery-NodeMCU-Development-Nachfolgermodell-ESP8266/dp/B071P98VTG/ref=sr_1_2_sspa?__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=31ALOK4N4JP8M&keywords=esp32&qid=1675879500&sprefix=esp3%2Caps%2C140&sr=8-2-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&smid=A1X7QLRQH87QA3&th=1))
* rs485 to TTL module ([example](https://www.amazon.de/DollaTek-MAX485-RS485-RS-485-Entwicklungsboard/dp/B07DK4QG6H/ref=sr_1_3?__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=1FDZBWOH0L8IV&keywords=rs485&qid=1675879857&sprefix=rs485%2Caps%2C207&sr=8-3))
* MP1584EN voltagregulator ([example](https://www.amazon.de/Senbeeda-MP1584EN-Converter-Abw%C3%A4rts-verstellbares/dp/B09K3H72QV/ref=sr_1_2_sspa?__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=1U9ZYAON3MRMX&keywords=MP1584EN&qid=1675879890&sprefix=mp1584en%2Caps%2C139&sr=8-2-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&psc=1))
* Connector to plug in the inverter (this is supplied with the inverter)
* header pins ([example](https://www.amazon.de/Einreihige-Buchsenleiste-Stiftleiste-Hochwertige-Kompatibel/dp/B09Z6X2DVR/ref=sr_1_10?__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=23D1NXRD83DFH&keywords=header+pins&qid=1675879923&sprefix=header+pins%2Caps%2C146&sr=8-10))
* AHT10 (optional) ([example](https://www.amazon.de/OPLLER-Hochpr%C3%A4Zises-Temperatur-Feuchtigkeits-Kommunikation/dp/B0BJNN98BG/ref=sr_1_3_sspa?crid=2S1K80EQPQRY7&keywords=aht10&qid=1675879959&sprefix=aht%2Caps%2C123&sr=8-3-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&psc=1))
* screwterminal 2x2 5mm ([example](https://www.amazon.de/Terminal-Schraubklemme-Steckverbinder-Arduino-Pin-110pcs/dp/B087RL3JC6/ref=sr_1_18_sspa?__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=UFPV959BDSV8&keywords=screw+terminal&qid=1675880029&sprefix=screwterminal%2Caps%2C164&sr=8-18-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9tdGY&psc=1))

![Screenshot 2022-10-09 104105](https://user-images.githubusercontent.com/106449034/217620032-305de170-1467-4b1a-a303-85153bc14c6a.jpg)

![20230206_190439](https://user-images.githubusercontent.com/106449034/217619974-96718f67-b86c-4043-a650-18a4dede71c5.jpg)

The ESP sits on header pins and the voltage divider sits underneath the ESP:
![20230206_190343](https://user-images.githubusercontent.com/106449034/217619937-891bc255-6fbc-4e9f-88b9-1d8206e2355d.jpg)

To enable the AHT10 temperature and humidity add the following to the YAML:
```
i2c:

sensor:
  - platform: aht10
    temperature:
      name: "Foxess inverter ambient Temperature"
    humidity:
      name: "Foxess inverter ambient Humidity"
```
