## How to enable NodeMCU board support in Arduino IDE

We use a IoT device board called NodeMCU. Like Arduino Uno board, it has many pins to connect sensors and LED lights, but also has built-in WiFi chip which we can use to send input data into IoT Cloud.

You have installed Arduino IDE at step 1. Now open the Arduino IDE.

Go to File -> Preferences, and get to a page like this:

![](https://i1.wp.com/theappslab.com/wp-content/uploads/2016/09/nodemcu.conf_.jpg)

Add this “http://arduino.esp8266.com/stable/package_esp8266com_index.json” to the “Additional Boards Manager URLs” field, and then hit “OK” button.

Restart Arduino IDE, and go to “Tools” -> “Board” -> “Board Manager”, and select “esp8266 by ESP8266 Community”. Click it and install.

![](https://i0.wp.com/theappslab.com/wp-content/uploads/2016/09/boardinstall.jpg)

Restart Arduino IDE and go to “Tools” -> “Board”, and select “NodeMCU 1.0” board.
Also set up corresponding parameters on CPU Frequency, Flash Size, etc, referencing to this screenshot.

![](https://i1.wp.com/theappslab.com/wp-content/uploads/2016/09/chooseboard.jpg)

