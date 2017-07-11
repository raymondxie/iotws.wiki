Blink test is the IoT hardware "hello world", it also serves to verify that we have set up the Arduino IDE for NodeMCU properly, and we can connect the board to computer using a USB-microUSB cable.

So go ahead to connect NodeMCU to your computer using provided USB cable, open up Arduino IDE and go to **File -> New** to create a new sketch code. No idea of what to write? Ok, we have provided the blink test code for you. Go to [Blink Test link](https://raw.githubusercontent.com/raymondxie/iotws/master/iotws_led.ino), copy and paste the content into the empty sketch window.

Now we need upload the code onto NodeMCU board for it to work on the device, but how does it know where the device is? Well, we need tell Arduino IDE that which device, which port.

Open Arduino menu: **Tool -> Board** and make sure _NodeMCU 1.0 (ESP-12E module)_ is selected. Also verify the board parameters look similar to this screenshot:
![Select NodeMCU board and port](https://i1.wp.com/theappslab.com/wp-content/uploads/2016/09/chooseport.jpg)
It is particularly important to select the correct port, and it should be something _cu.SLAB_USBToUART_ on Mac OSX, or a _COM Port_ on Windows. How do you know which _COM Port_ to pick? Just unplug the USB, and see which _COM Port_ disappears, and plugin back, and see which _COM Port_ appears.

Now click the **Upload icon**, the right arrow icon on the top left of Arduino IDE, and observe that the sample code is loaded onto board. Once completed loading, the on-board Red LED should blink once per second.

Good job, you've sent out **Hello world** message to IoT world!

**Bonus point**

If your packet does not contain a LED, you can skip this exercise. If you have a LED in your packet, you can also hook up the LED in the kit to another pin, and modify the sketch code to blink your own LED at that pin, such as this wiring: ![a reference image on the wiring of LED](https://i1.wp.com/theappslab.com/wp-content/uploads/2016/09/blinkLED.jpg).

