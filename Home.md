# ESP8266 WiFi Control of a LEGO Motor

## ..in order to feed a fish for a week.

Initial idea from:

* http://www.internetoflego.com/lego-train-automation-wifi-controlled-nodemcu-esp8266/

Parts list (~ $20):

* https://www.sparkfun.com/products/13711
* https://www.sparkfun.com/products/14451

"Final" design:

* USB charger for the ESP8266.
* 9V battery drives the motor.
* Food pellets fit in LEGO pieces.
* Server sends "fwd" command to ESP8266 via crontab+curl.

To build/upload:

* `platformio run`
* `platformio run --target upload`

https://photos.app.goo.gl/qbVrROY13MC14Qdu1