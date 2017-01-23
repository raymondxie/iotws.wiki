## How to enable NodeMCU board support in Arduino IDE

In this workshop, we use a IoT device board called NodeMCU. Like Arduino boards, it has many pins to connect sensors and LED lights. But it also has built-in WiFi chip which we can use to send data into IoT Cloud Service.

By now, you should have Arduino IDE software installed on your computer. 

1. Open the Arduino IDE, and go to **File -> Preferences**, and get to a page like this:

![](https://i1.wp.com/theappslab.com/wp-content/uploads/2016/09/nodemcu.conf_.jpg)

2. Add this “_http://arduino.esp8266.com/stable/package_esp8266com_index.json_” to the “_Additional Boards Manager URLs_” field, and then hit **OK button**.

3. Restart Arduino IDE, and go to **Tools -> Board -> Board Manager**, and select “_esp8266 by ESP8266 Community_”. Click **Install button** to enable NodeMCU board.

![](https://i0.wp.com/theappslab.com/wp-content/uploads/2016/09/boardinstall.jpg)

4. Restart Arduino IDE and go to **Tools -> Board**, and select _NodeMCU 1.0(ESP-12E module)_ board.
Also set up corresponding parameters on CPU Frequency, Flash Size, etc, referencing to this screenshot.

![](https://i1.wp.com/theappslab.com/wp-content/uploads/2016/09/chooseboard.jpg)

