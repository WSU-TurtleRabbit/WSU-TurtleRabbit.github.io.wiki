# work in progress

# Testing moteus controller and motor

This guide will explain the basics on setting up a raspberry pi 4 with a moteus controller and the mjbots pi3hat.

### Used products
- Tarot 4008 Martin BLDC Motor (18N/24 Pole 330 KV) (the motor...)
- moteus r4.11 controller (motor controller)
- mjbots pi3hat r4.5 (used to control multiple motor controllers)
- raspberry pi 4 (main brains of the system)
- Lab power supply

### Hardware setup
The first step is to create the power and CAN cables. 

For the power cables, two female XT30 connectors must be used. For the current setup, with the use of a lab power supply to power the motor, the XT30 power cables have been connected to a 2.5 mm pin plug, suitable for the lab power supply. Make sure of the polarity, the connectors have the polarity written on them.

For the CAN cables. Three different coloured wires must be stripped and crimped using a crimping tool and the provided crimps. make sure to not crimp the part where the wire will later be inserted. Also make sure to use a crimping tool that is suitable. It should be specified for a JST ph3 2mm crimps. This YouTube [video](https://www.youtube.com/watch?app=desktop&v=GZOh1NzqzzU&list=WL&index=7&t=452s) from the channel Teaching tech can be helpful. An example can be seen in the picture below.

<p align="center" transform: rotate(45deg)>
  <img src="https://github.com/user-attachments/assets/68341b45-0979-4dca-9718-e579adb3c72e" alt="drawing" width="300" height="400"/>
</p>

Now the motor must be soldered to the motor controller. This [video](https://www.youtube.com/watch?v=dbV0jIN8Ay4) from mjbot will be helpful for soldering.

For the controller to recognize the position of the motor, it uses a magnetic encoder on the back of the controller. To assist in this, the provided magnet is attached to the motor using a special 3d printed bracket. To connect the magnet holder to the motor a 3 x 5 mm screw must be used with a flushed head. To hold the motor and controller together, a 3d printed stand is used. The link for the Onshape CAD files for all of it are given below.

[Magnet holder](https://cad.onshape.com/documents/2e153ed681eebdaaf7d8b251/w/812046ec1f7423f1131365f5/e/11d4fae96f4f657fb80e7d1d?renderMode=0&uiState=678a451ea83d3e71e8c5b4d5)

[Motor and Moteus controller stand](https://cad.onshape.com/documents/851867438a32ccbffa986610/w/7df0f64bb0e89a69220c79dc/e/2511706e4b5a8bb98b24bf8b?renderMode=0&uiState=678a4575d14a07639b77bab8) (edited from mjbots)



Now the last step is to connect the wires and fix the pi3hat onto the raspberry pi 4, like shown in the picture.

<p align="center">
      <img src="https://github.com/user-attachments/assets/7a9d60c4-60d1-4015-92c5-cf368e0f746a" alt="drawing" width="600" height="400"/>
</p>

### software setup
For the image on the raspberry pi, here the generic Raspberry pi Os (64-bit) with desktop is used, and is flashed onto an sd card.
The pi can be booted up using SSH and can be connected to your local hotspot. The password for the wifi as well as ssh can be edited in the imager itself, like the [raspberry pi imager](https://www.raspberrypi.com/software/).

The commands below can then be used to setup moteus. This can be done through SSH or directly on the pi.

`sudo apt update`  

`sudo apt upgrade`  

`python -m venv --system-site-packages moteus-venv`  

`source moteus-venv/bin/activate`  

`pip install moteus`  

`sudo apt install libraspberrypi-dev`  


To install pi3hat.
 
`sudo bash`  

`source moteus-venv/bin/activate`  

`pip install moteus-pi3hat`

 
To test if the motor controller is connected to the motor, this command can be used -  
`moteus_tool -t 1 --info`  

It should output something similar to this, if everything was successful.

<p align="center">
  <img src="https://github.com/user-attachments/assets/51ef7ff9-1322-4cf1-a42b-90905cf75555" alt="drawing" width="800" height="250"/>
</p>

now if the can cable is connected to 1, you can directly control the motor. 

To control the motor the console commands can be used, which is started using

`moteus_tool -c`  

After which the motor can be controlled with the command ``d pos (position) (velocity) (torque)`` example `d pos nan 2 nan` , setting nan will chose values use accordingly.
This will run the motor, at a velocity of 2 revolutions per second. To stop the motor `d stop` can be used. further commands can be found [here](https://github.com/mjbots/moteus/blob/main/docs/reference.md)

# Set up of Robot

This guide will document the steps to create a full robot, including the hardware and software parts.

# hardware side

### Used products
- Tarot 4008 Martin BLDC Motor (18N/24 Pole 330 KV)    x 4
- moteus r4.11 controller                              x 4
- mjbots pi3hat r4.5                                   x 1   
- raspberry pi 4                                       x 1
- mjbots power dist r4.5b                              x 1
- bearings to make wheels
- alluminium for the base plate, mid plate, motor mounts, wheel chassis
- Lipo battery and charger 

## Setup 
### making of omnidirectional wheels
The exact parts can be found from the cad model.
This requires the two covers of each wheel to be milled from metal. The wheel chassis is 3d printed from PETG. Each of the small wheels on the omnidirectional wheels are made from two bearings, a dowel pin, two washers and 2 X rings. The parts are put together and screwed in with glue so they do not come undone from the vibration.

After soldering 4 motors to it's controller, they can be attached to the motor controller mounts, with the magnet mounts for the encoder. These wheels are then attached to the motors.

It should look something like this
<p align="center">
  <img src="https://github.com/user-attachments/assets/f76e24f4-0140-4f29-8b8c-3e17d5d65d1e" alt="drawing" width="650" height="800"/>
</p>

## Electrical design of kicker
current schematic of solenoid charger for the kicker module

<p align="center">
  <img src="https://github.com/user-attachments/assets/aa964377-696d-41ab-b7f7-b70d99313f78" alt="drawing" width="800" height="550"/>
</p>

### working of charger
The 22v battery charges the inductor and when the inductor is disconnected by the mosfet, the sudden change in current, causes the inductor to pruduce a high voltage, which is stored in the capacitor. The mosfet is sitched rappidly, thereby increasing the voltage to 200v. This forms a simple boost ciruit. Once the capacitor is charged, The second mosfet connects the capacitor to the solenoid to fire it.

### component choices
inductor - 200 uH, 4.6A  -  https://www.mouser.de/ProductDetail/Bel-Signal-Transformer/HTTI-100-4.6?qs=olJun0bQHM%252B8IJlonsm%2Fag%3D%3D
main capacitor - 250v, 1800uF - https://www.mouser.de/ProductDetail/Chemi-Con/EKMR251VSN182MA45S?qs=sGAEpiMZZMvwFf0viD3Y3Yzp2S1fAIX71519I8HmpXs%3D



# Software side

Make a fresh flash of the latest rpi os on an sd card and insert it on to your rpi4.
Then before updating and upgrade the pi, clone the robot-client repo from [here](https://github.com/WSU-TurtleRabbit/robot-client/tree/dev-2025) to clone the specific dev-2025 branch use this command 
``git clone -b dev-2025 https://github.com/WSU-TurtleRabbit/robot-client/tree/dev-2025``

Then give permission to run the file and run the command with sudo privileges 

``chmod a+x rp4.sh``

``sudo ./rp4.sh``

This will update and upgrade the file as well as set up everything. it will also run sudo su, if it did not make sure to run 

``sudo su`` 

as well as activate the environment using 

``activate_venv``

The moteus commands from before should also be available now.

The next step is to change the id's of all of the motors individually. The best way to do this is to connect on of the controller to the pi3hat on JC1 and run the following commands. More information can be found [here](https://github.com/WSU-TurtleRabbit/WSU-TurtleRabbit.github.io/wiki/Motor-Calibration#step-31-change-id-of-the-moteus-motor) 

First enter the console and change the id of the motor controller from its default 1 to 2.
`moteus_tool -c`
`conf set id.id 2`
You will not get an OK here, press ctrl + C and then enter.

Enter the console again to write the changes 
`moteus_tool -c`
`conf write`
then press ctrl + c and then enter.

Once the Id has been set, move the cable to the second position (JC2), Do this for every controller by first placing it on JC1 and changing the Id.

Once this has been setup, the calibrate bash script can be run, to calibrate all of the motors. (I had to remove the sudo prefix from the command in the file)
This will rotate the motor and calibrate and can take up to 5 minutes.

Once it is calibrated, the Test.py can be run to see all of the motors turn and output its data.

A modification to the Test.py can be made so that it stops properly after a set amount of steps.
Find the while loop and modify it to this  

`step = 0` 

`while step < 1000:`  

`step = step + 1`

Outside of the while loop at the end, add this to smoothly stop the motor


`await transport.cycle([x.make_stop() for x in servos.values()])`

<!-- To run the run.py I had to modify the code, adding __init__.py to the dummy folder as well as adding this to the beginning of the run.py file. you can do this if you face any error with module not being found
`import sys
import os
sys.path.insert(0, os.path.abspath(os.path.join(os.path.dirname(__file__), 'src')))`-->

