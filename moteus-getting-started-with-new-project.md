# work in progress
### Used products
- Tarot 4008 Martin BLDC Motor (18N/24 Pole 330 KV) (the motor...)
- moteus r4.11 controller (motor controller)
- mjbots pi3hat r4.5 (used to control multiple motor controllers)
- raspberry pi 4 (main brains of the system)

### Hardware setup
The first step is to create the power and can cables. For the power cables, the XT30 connectors must be used. For the current setup, with the use of a lab power supply to power the motor, the XT30 power cables have been connected to a suitable connector for the power supply as shown in the image.

(insert image)

For the can cables. Three different coloured wires must be stripped and crimped using a crimping tool and the provided crimps. make sure to not crimp the part where the wire will later be inserted. An example can be seen in the picture below.

(insert image)

Now the motor must be soldered to the motor controller. This video from mjbot will be helpful for soldering. https://www.youtube.com/watch?v=dbV0jIN8Ay4

For the controller to recognize the position of the motor, it uses a magnetic encoder on the back of the controller. To assist in this, the provided magnet is attached to the motor using a special 3d printed bracket. To hold the motor and controller together, a 3d printed stand is used. The CAD files for all of it are given below.

(include cad files)

Now the last step is to connect the wires and fix the pi3hat onto the raspberry pi 4, like shown in the picture.

(insert image)

### software setup
For the image on the raspberry pi, here the generic Raspberry pi Os (64-bit) with desktop is used, and is flashed onto an sd card.
The pi can be booted up using SSH and can be connected to your local hotspot. The password for the wifi as well as ssh can be edited in the software while using raspberry pi imager to flash.

(below repeat commands to set up)

To control the motor the console commands can be used, which is started using
`moteus_tool -c`
After which commands like this can be used
`d pos nan 2 nan`
This will run the motor, at a speed of 2 revolutions per second. To stop the motor the following command can be used
`d stop`





