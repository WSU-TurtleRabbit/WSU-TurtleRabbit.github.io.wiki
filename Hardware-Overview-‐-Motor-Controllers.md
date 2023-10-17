## Moteus Brushless Controller Setup Guide - Raspberry Pi

### Introduction

This guide will run through the initial setup of the moteus controller and its Python library. It will present syntax for sending commands in both velocity and position modes, printing the state of the controller, reading and writing individual registers (such as temperature or position) and will go over operating the controller through the pi3hat. It will then describe the PID-tuning heuristic provided by the official documenation. 

If you are a WSU student, it is likely that the moteus boards will already have the firmware installed, and that the moteus library is installed on the Raspberry Pis. You should have the developer kit, which is a single motor on a stand, and omnidirectional robots with multiple motors attached. If it is your first time using moteus, you can learn how to send commands to the motor with the developer kit. It's an ideal starting point and comes with official moteus videos showcasing the capabilities of the motor. At the time of writing this, our chassis prototype is still in progress, so this information has been compiled almost entirely with the developer kit.

To setup the moteus controller initially with the developer kit, it is reccomended that you clamp it to a desk to ensure it doesn't jump around when it moves abruptly. If using the chassis, make sure that the motor you're setting up or experimenting with can spin freely (place the robot on a box). 

If it is your first time using the controller, we recommend using the fdcanusb data cable (JST PH-3 connector) and power cable (mains outlet cable and XT30 connector) to send commands to moteus. 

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

- Raspberry Pi 
- Moteus brushless controller
- Internet connection (WSU students: use your iPhone hotspot)

## Quick Reference Guide

### Installing Moteus

Execute these commands in the terminal:

#### Update Package List 
  ```bash
  sudo apt update
  ```
   
#### Install moteus Library 
   ```bash
   pip3 install moteus 
   ``` 
  
#### Install tview 
   ```bash
   sudo apt install python3-pyside2* python3-serial python3-can python3-matplotlib python3-qtconsole   
   sudo pip3 install asyncqt importlib_metadata pyelftools  
   sudo pip3 install --no-deps moteus moteus_gui  
   ```

#### Update Firmware (if necessary) 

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


#### Real example of command    
   ```bash
   python3 -m moteus.moteus_tool --target 1 --flash ~/Downloads/20230926-moteus-1f4a19554a2b99578cdf566ec5172ee7ddc8304f.elf   
   ```
#### Example console log    
   ```bash
   eren@raspberrypi:~ $ python3 -m moteus.moteus_tool --target 1 --flash ~/Downloads/20230926-moteus-  
   1f4a19554a2b99578cdf566ec5172ee7ddc8304f.elf  
   Read ELF file version 0x00000105: 349532 bytes  
   Captured old config to /tmp/moteus-config-p5vmozhr.cfg  
   ```

#### Calibrate Controller   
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

#### Send Commands in tview (optional)    
   In tview: 
   ```bash 
   d pos <pos> <vel> <max_torque>  
   Also:  
   d pos <pos> <vel> <max_torque> [options...]  
   ```

   ### Python Snippets 

- [Unofficial Example Script](https://github.com/WSU-TurtleRabbit/rabbit-code/blob/main/VelocityControl.py)

#### Send Velocity Command    
   ```python
   import moteus
   import math
   import asyncio 

   async def main(): #Define asynchronous function
       c = moteus.Controller(id=1)
       await c.set_stop() #Send stop command (always use this to clear motor of faults)
       while True: #Motor must receive command every 100 milliseconds
           await c.set_position(position=math.nan, velocity=1, query=True) 
           await asyncio.sleep(0.05)
   asyncio.run(main())
   ```


