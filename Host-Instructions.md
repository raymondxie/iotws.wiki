**This page is intended for host instructors**

If you are a designated host instructor for Oracle Code event for a particular city, please contact Raymond Xie at yuhua.xie@oracle.com. I will give you some security credentials to access various components, and add you in the IoTCS instance.

## Laptops
During each event, we will need one laptop for showing IoTCS console for IoTWorkshop, and another laptop for displaying Score Board for Pac-Man on a String game.

## Video recordings
We have recorded a video explaining the actual details of IoT Workshop session. Please check it out here:
[IoT Workshop session](https://youtu.be/8DLkhm8qAaE)

We also made a video about the Pac-Man on a String game, explaining how you play the game, as well as how the game was built:
[Pac-Man on a String](https://youtu.be/iVaPkm7NdwQ)

As a host, you need to setup the equipment before you start the IoT Workshop session, or have the Pac-Man game ready for play. Here are the videos showing how to setup system and verify the setup is ready:

[IoT Workshop setup](https://youtu.be/nIsMFwguG7s)

[Pac-Man on a String game setup](https://youtu.be/GSO547giA24)

## Note
The router and Raspberry Pi have been pre-configured to specific setup to work together. Also during participant's exercises, the sample code has the proper wifi and mqtt credentials, so it should just work.

If there are any issues that you need to re-configure router or Raspberry Pi, please contact Raymond Xie at yuhua.xie@oracle.com.

## Network Router
The first thing is to connect conference network connection wire to the router, start up the router, and wait for its AP network "oc-iotws" to be available.

    AP: oc-iotws / IoTWorkshop
    IP range: 192.168.20.x

Then you can connect your computer to the WiFi network, with "IoTWorkshop" as the WiFi password.
Once you are on "oc-iotws" wifi network, please check you have Internet access by going to a public website. You should have direct Internet access, without any hotel or conference splash page asking for another credential.

If there is any security setup blocking your computer to have direct access to Internet, raise the issue to conference organization to bypass such security setup.  

## Network Switch
Connect the Switch to conference network drop, and connect your computer using Ethernet cable to the Switch. Make sure your computer can go to Internet without any security block.

This Switch will be used by Pac-Man on a String game box to send game events and scores to Oracle backend, as well as a computer to show the Scoreboard/Leaderboard. There is no way for the game box to bypass security check, so please make sure you have direct Internet access from the Switch, without any splash page asking for passcode, etc.

Your computer is recommended to connect to Switch through Ethernet cable too, to ensure that it has good connection to Internet. The Scoreboard page showing on your computer, https://apex.oracle.com/pls/apex/f?p=pacman, has logic to receive game events and scores from Internet, so it is important to have a reliable Internet connection.

## Raspberry Pi
The Raspberry Pi should be connected to router over an Ethernet to ensure reliable network connection.
Once wired to router, the Raspberry Pi should get a fixed IP address: **192.168.20.251**. The Router is configured to reserve that IP address for the Raspberry Pi.

The Raspberry Pi is also configured to get WiFi connection from the "oc-iotws" with fixed IP address at **192.168.20.250**. This is for backup purpose (e.g. you've lost the Ethernet cable connecting Raspberry Pi to router). If using "wifi" option, participants need to change the MQTT host in the sample code to 192.168.20.250.

**Updated on April 10, 2017**  
For all the events after April 15, we have a new IoTCS instance as the previous instance used for earlier events has expired. Since the Raspberry Pi was provisioned to work with the old IoTCS instance, you need to do this step to update the Raspberry Pi with new provision to work with the new IoTCS instance.

    Login Raspberry Pi by:    ssh pi@192.168.20.251
    Change directory to:      cd iot-workshop
    Update content by:        git pull
    Restart Raspberry Pi by:  sudo reboot

After you have started up Raspberry Pi, wait for about 30-60 seconds, as there is some setup to start IoTCS client application automatically after some time delay. Then you should log in IoTCS instance and go to "Messages" page, check "Refresh every 5 seconds", and observe the message refresh.  Turn the "rotary angle switch" on the GrovePi, and you should see the "angle" reading changes.  This step is a quick test, to ensure Raspberry Pi has proper Internet connection, and the IoTCS client application has started up properly to work with IoTCS instance.

If you do not see the "angle" value being updated in IoTCS instance, please log in to Raspberry Pi by:

    ssh pi@192.168.20.251

and restart the Raspberry Pi by:

    sudo reboot

Sometimes, IoTCS client application starts too early before the router actually gains Internet access. That will lead to client application in a "bad" state. After you verify Raspberry Pi has Internet access by pinging a public website, a reboot of Raspberry Pi would resolve the issue.

**To properly shutdown Raspberry Pi**

Raspberry Pi is a computer, and you don't shut down computer by just pulling the power plug. If Raspberry Pi is not shut down properly, the SD card could be corrupted which leads to problem in its future tours.

To shutdown Raspberry Pi, log in (ssh pi@192.168.20.251), and issue this command:

    sudo shutdown -h 0

then wait for about 15-20 seconds, and you can pull the power cord.

## IoTCS
You must contact Raymond Xie at yuhua.xie@oracle.com, before the event, to add you in the IoTCS system, so that you can show the messages in IoTCS instance to participants.

iotcs instance: 
https://iottrial3227-usoraclecodeetrial57565.iot.us.oraclecloud.com/ui/

Identity Domain: usoraclecodeetrial57565

Note: please contact Raymond at yuhua.xie@oracle.com to add your email for your access

You can go to message page directly:

https://iottrial3227-usoraclecodeetrial57565.iot.us.oraclecloud.com/ui/?root=applicationID&applicationID=AAAAAATQOLYA-AE&applicationPageAAAAAATQOLYA-AE=app_dataAndExplorations&app_dataAndExplorations=appMessages

## Pac-Man on a String

For background about the build and game mechanism, you can check out this instructable page:
http://www.instructables.com/id/Pacman-on-a-String/

On your computer, you can go to this webpage for display the Scoreboard and Leaderboard:
score board:  https://apex.oracle.com/pls/apex/f?p=pacman

After you get to the ScoreBoard / LeaderBoard page, please select your city on the dropdown list, to start recording games played in your city.

Press the button on the game box to start the game. The game lasts for about 50 seconds, and the LED turns to rainbow color to indicate the end of a game.

When a game is over, an input box and a button will appear on score board. Please input player name, and click "Save Game Score" button. 

**Note**: it is important to click the button, not just an Enter key. Also you have got only 15 seconds to save the score, Pac-man will kick in auto-play mode after 15 seconds and you lose your score!

Press the button on the game box to wake it up from auto-play mode, so a player can start game and take over the control of game movement.
