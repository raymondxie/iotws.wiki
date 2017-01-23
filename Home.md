## IoT Workshop Wiki Page

Internet of Things (IoT) has gained some traction and expected to grow significantly in the coming years. At Oracle Code 2017 events, this IoT Workshop provides an opportunity for you to get a hands-on experience on the topic, and hope it opens the door for you to this wonderful IoT world. Have fun!

We assume the audience of this workshop are software developers with no prior experience in electronic dev board, so we will start with preparing your environment to work with electronic dev board, as explained in the Part 1 below. It is highly recommended that you have tried the steps in Part 1, before you attend the workshop.

If you have played with Arduino board before, please still go over Part 1 quickly to ensure you have everything needed for this Workshop.

When you attend the workshop, you will receive an IoT packet containing these parts:
![IoT board and parts](https://i1.wp.com/theappslab.com/wp-content/uploads/2016/09/IMG_8798.jpg)

During the workshop, you will upload different sketch codes onto the board, and test light, button, play a tune, and send a message into Oracle IoT Cloud Service. This is the diagram on how the things (or Internet of Things) in this workshop are connected together.
![IoTWorkshop Flow Diagram](https://i0.wp.com/theappslab.com/wp-content/uploads/2016/09/iotws_diagram-1.jpg)


## Part 1 - Environment Setup
We will use Arduino IDE for writing and uploading code to dev board. Please follow the steps to prepare your development environment:

1. Download Arduino IDE software from [https://www.arduino.cc/en/Main/Software](https://www.arduino.cc/en/Main/Software). Please choose the correct platform for your computer. 

2. install Arduino IDE on your computer, based on platform:  [Windows](https://www.arduino.cc/en/Guide/Windows), [Mac OSX](https://www.arduino.cc/en/Guide/MacOSX), or [Linux](https://www.arduino.cc/en/Guide/Linux).

3. enable NodeMCU board support in Arduino IDE, [see details](https://github.com/raymondxie/iotws/wiki/Enable-NodeMCU);

4. download and install driver for NodeMCU for [Windows](https://www.silabs.com/Support%20Documents/Software/CP210x_Windows_Drivers.zip), [Mac OSX](https://www.silabs.com/Support%20Documents/Software/Mac_OSX_VCP_Driver.zip), [Linux 3.x](https://www.silabs.com/Support%20Documents/Software/Linux_3.x.x_VCP_Driver_Source.zip) or [Linux 2.6.x](https://www.silabs.com/Support%20Documents/Software/Linux_2.6.x_VCP_Driver_Source.zip)

## Part 2 - IoT in Action
Now that you have development environment properly setup with the hardware board on hands, let's start!

1. Blink test

This is equivalent to the "Hello World" program when you are learning a new language.
Refer [this link](https://github.com/raymondxie/iotws/wiki/Blink-Test) for source code, and more details.

2. Play a tune

Demonstrate that IoT device NodeMCU interacts with services on the Internet. Refer for source code and more details.

3. Send a message to IoT Cloud Service

Send a message into Oracle IoT Cloud Service (IoTCS) by press of a button. Refer for source code and more details.

