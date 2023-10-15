## Moteus Brushless Controller

The first section of this document will give a quick set of instructions on setting up and programming the moteus controller. The second section will explain those steps in detail. 


## Requirements

- Raspberry Pi 
- Moteus brushless controller
- Internet connection (WSU students: use iPhone hotspot)

## Quick Reference Guide

Type the following commands in the terminal:

1. **Update Package List**:  
   `sudo apt update`  
   
2. **Install moteus Library**:  
   `pip3 install moteus`  

3. **Install tview**:  
   `sudo apt install python3-pyside2* python3-serial python3-can python3-matplotlib python3-qtconsole`  
   `sudo pip3 install asyncqt importlib_metadata pyelftools`  
   `sudo pip3 install --no-deps moteus moteus_gui`  

4. **Calibrate Controller**:  
   `python3 -m moteus.moteus_tool --target 1 --calibrate`  

5. **Remove Position Limits**:  
   In tview, execute:  
   `conf set servopos.position_min nan`  
   `conf set servopos.position_max nan`  
   `conf write`  

6. **Send Commands in tview:**  
   In tview:  
   `d pos <pos> <vel> <max_torque>`  
   Also:  
   `d pos <pos> <vel> <max_torque> [options...]`

   ### Python moteus Library

1. **Import Libraries**:  
   `import moteus`  
   `import math`  
   `import asyncio`  

2. **Define Asynchronous Function**:  
  ```python
  async def main():
      c = moteus.Controller(id=1)  # Initialize the controller with ID=1
      await c.set_stop()  # Send stop command

   









