## Moteus Brushless Controller Setup Guide - Raspberry Pi

### Introduction

This guide will run through the initial setup of a moteus controller and its Python library. It will present syntax for sending commands in both velocity and position modes, demonstrate how to read and print the state of the controller, and explain how to read and write individual registers such as temperature and position registers. Additionally, the guide will cover how to operate the controller using a Pi3Hat and will explore the PID-tuning heuristic as provided in the official documentation. 

If you are a WSU student, it's likely that the moteus boards will already have the firmware installed, and the moteus library should be installed on the Raspberry Pis. You'll typically have access to a developer kit, which includes a single motor mounted on a stand. You may also have omnidirectional robots equipped with multiple motors. If you are new to moteus, we recommend learning how to send commands to the motor using the developer kit before attempting to control multiple motors simultaneously, e.g. with a Pi3Hat.

To set up the moteus controller with the developer kit, clamp it down so that it doesn't leap from your desk when it moves abruptly (like a sudden stop). If using a chassis, make sure the motor can spin freely (place the robot on a box). 

For the developer kit, we recommend using the fdcanusb data cable (JST PH-3 connector) and power cable (mains outlet cable with XT30 connector) to send commands to moteus. 

### Official Documentation

- [Raspberry Pi Installation](https://github.com/mjbots/moteus/blob/main/docs/raspberry_pi.md)
- [Reference Manual](https://github.com/mjbots/moteus/blob/main/docs/reference.md)
- [Python Examples](https://github.com/mjbots/moteus/tree/main/lib/python/examples)
- [Python Library Source Code](https://github.com/mjbots/moteus/blob/main/lib/python/moteus/moteus.py)
- [Latest Firmware Release](https://github.com/mjbots/moteus/releases)
### Official Video Tutorials
- [Custom Power Cables](https://www.youtube.com/watch?v=f6WtDFWuxuQ&t=528s)
- [Intro to pi3hat](https://www.youtube.com/watch?v=aJKB5TGMtuI)

### Requirements

- Raspberry Pi and OS on SD card
- Moteus brushless controller
- Internet connection (WSU students: use your iPhone hotspot)

## Quick Reference Guide

### Installing Moteus and relative modules

** When you want to run Tview application, make sure that you are having the HDMI CABLE at **port 0**



Execute these commands in the terminal:

#### 1. Update Package List 
  ```bash
  sudo apt update
  ```
**If you're using newer raspberry pi versions, please do the following before installing any Moteus Library**
There are multiple ways to do it, but for simplicity of ROBOCUP, please use the following
*some of the steps are based of the YouTube Video [Insall Multiple Python Versions on Raspberry pi](https://youtu.be/QdlopCUuXxw?si=9KFvoW734eO6PF-s)

#### 2. Remove the EXTERNAL MANAGE FILE 
  ```bash
  sudo rm -rf /usr/lib/python3.11/EXTERNALLY-MANAGED
  ```
  -> This will allow you to stop receiving and external managed error

Since the newer raspberry pi os will be compatible for the newer moteus libraries. Thus set 3-12 about replacing os with 3.7 was removed.
see [here](https://github.com/WSU-TurtleRabbit/WSU-TurtleRabbit.github.io/wiki/Installing-additional-python-version-onto-raspberrypi) for how to install another python version onto RaspberryPi.

#### 13. Install Moteus Library 
   ```bash
   sudo pip3 install moteus
   ```
##### You may get into an error for installing the following, please do `pip install --upgrade pip` and try again.
*This should not be impacting the python version, it's only pip*
   ``` bash   
   pip3 install moteus-pi3hat 
   ``` 
  
#### 14. Install Tview 
   ```bash
   sudo apt install python3-pyside2* python3-serial python3-can python3-matplotlib python3-qtconsole   
   sudo pip3 install asyncqt importlib_metadata pyelftools  
   sudo pip3 install --no-deps moteus moteus_gui  
   ```
#### 15. Running Tview !
** When you want to run Tview application, make sure that you are having the HDMI CABLE at **port 0**
#### 15.1 Running on the test motor : 
```bash
   sudo tview --target 1
```
#### 15.2 Running pi3hat
```bash 
sudo python3 -m moteus_gui.tview --pi3hat-cfg '1=1,2=2;3=3,4=4' -t 1,2,3,4
```


> **Note: The following is quoted from the official documentation.**

> - [Flashing over CAN](https://github.com/mjbots/moteus/blob/main/docs/reference.md#flashing-over-can)  
>   The latest firmware can be downloaded from: [moteus releases](https://github.com/mjbots/moteus/releases)
> 
> You need the file named `YYYYMMDD-moteus-HASH.elf` NOT the one named "bootloader".
> 
> Download that file and save it somewhere on your computer, then substitute its path in place of `path/to/file.elf` in the following command:
> 
> ```bash
> python3 -m moteus.moteus_tool --target 1 --flash path/to/file.elf
> ```


#### Real Example of Command    
   ```bash
   python3 -m moteus.moteus_tool --target 1 --flash ~/Downloads/20230926-moteus-1f4a19554a2b99578cdf566ec5172ee7ddc8304f.elf   
   ```
#### Example Console Log    
   ```bash
   eren@raspberrypi:~ $ python3 -m moteus.moteus_tool --target 1 --flash ~/Downloads/20230926-moteus-  
   1f4a19554a2b99578cdf566ec5172ee7ddc8304f.elf  
   Read ELF file version 0x00000105: 349532 bytes  
   Captured old config to /tmp/moteus-config-p5vmozhr.cfg  
   ```

#### Calibrate the Controller   
   First, make sure the motor can spin freely, then execute:  
   ```bash
   python3 -m moteus.moteus_tool --target 1 --calibrate  
   ```
 

#### Remove Position Limits    
   In tview, execute:  
   ```bash
   conf set servopos.position_min nan  
   conf set servopos.position_max nan  
   conf write 
   ``` 

#### Send Position Commands in Tview (optional)    
   In tview: 
   ```bash 
   d pos <pos> <vel> <max_torque>  
   ```
   For more options:  
   ```bash
   d pos <pos> <vel> <max_torque> [options...]  
   ```

   ### Python Fundamentals for Moteus

- [Unofficial Example Script](https://github.com/WSU-TurtleRabbit/rabbit-code/blob/main/VelocityControl.py)

#### Send Velocity Command (single motor)  
   Use `set_position(position=math.nan, velocity=x)` in a loop to send a continuous velocity command:
   ```python
   # Python Script to Control Moteus Motor with a Constant Velocity

   import moteus
   import math
   import asyncio 

   # Define main asynchronous function
   async def main():

       # Initialise controller with id=1
       c = moteus.Controller(id=1) 

       # Send stop command (always use this to clear the motor of faults)
       await c.set_stop()

       # Infinite loop to send commands to the motor (motor must receive a command every 100ms)
       while True: 

           # Send a velocity command to the motor
           # position=math.nan implies that we are not controlling position
           # velocity=1 sets the motor to 1 revolution per second
           state = await c.set_position(position=math.nan, velocity=1, query=True) 
           
           # Print the entire state of the controller
           print(state)

           # Print only the position register
           print("Position:", state.values[moteus.Register.POSITION])

           # Sleep for 20ms (should not exceed 100ms)
           await asyncio.sleep(0.02)

   # Run the main asynchronous function
   asyncio.run(main())
   ```

   The above example will rotate the motor at a constant velocity, print the state of the controller (a range of values including current 
   position, temperature and velocity), and also print the individual position register. 

 
