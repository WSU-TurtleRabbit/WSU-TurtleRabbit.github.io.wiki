## Moteus Brushless Controller

The first section of this document will give a quick set of instructions for setting up and programming the moteus controller. The second section will explain those steps in detail. 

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

Enter the following commands in the terminal:

1. **Update Package List**:  
   `sudo apt update`  
   
2. **Install moteus Library**:  
   `pip3 install moteus`  

3. **Install tview**:  
   `sudo apt install python3-pyside2* python3-serial python3-can python3-matplotlib python3-qtconsole`   
   `sudo pip3 install asyncqt importlib_metadata pyelftools`  
   `sudo pip3 install --no-deps moteus moteus_gui`  

4. **Update Firmware (if necessary)**:  

> **Quote from official documentation:**
> 
> - [Flashing and building firmware](https://github.com/mjbots/moteus/blob/main/docs/reference.md#flashing-and-building-firmware)  
>   To build the moteus firmware, an x86-64 Ubuntu 20.04 or 22.04 system is required.
> 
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
> **[end quote]**

   -**Real example of command**:  
   `python3 -m moteus.moteus_tool --target 1 --flash ~/Downloads/20230926-moteus-1f4a19554a2b99578cdf566ec5172ee7ddc8304f.elf`  

   -**Example console log**:  
   ```bash
   eren@raspberrypi:~ $ python3 -m moteus.moteus_tool --target 1 --flash ~/Downloads/20230926-moteus-  
   1f4a19554a2b99578cdf566ec5172ee7ddc8304f.elf  
   Read ELF file version 0x00000105: 349532 bytes  
   Captured old config to /tmp/moteus-config-p5vmozhr.cfg  
   ```

5. **Calibrate Controller**:  
   First, make sure the motor can spin freely, then execute:  
   `python3 -m moteus.moteus_tool --target 1 --calibrate`  

6. **Remove Position Limits**:  
   In tview, execute:  
   `conf set servopos.position_min nan`  
   `conf set servopos.position_max nan`  
   `conf write`  

7. **Send Commands in tview (optional):**  
   In tview:  
   `d pos <pos> <vel> <max_torque>`  
   Also:  
   `d pos <pos> <vel> <max_torque> [options...]`

   ### Python Moteus Library  

- [Unofficial Example Script](https://github.com/WSU-TurtleRabbit/rabbit-code/blob/main/VelocityControl.py)

1. **Send Velocity Command**:  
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


