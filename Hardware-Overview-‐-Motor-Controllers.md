## Moteus Brushless Controller

The first section of this document will give a quick set of instructions on setting up and programming the moteus controller. The second section will explain those steps in detail. 


## Requirements

### Hardware Requirements
- Raspberry Pi 
- Moteus brushless controller
- Internet connection (WSU students: use your iPhone hotspot)

## Quick Instruction List

Type the following commands in the terminal:

1. **Update Package List**:  
   `sudo apt update`  
   
2. **Install moteus Library**:  
   `pip3 install moteus`  

3. **Install tview**:  
   `sudo apt install python3-pyside2* python3-serial python3-can python3-matplotlib python3-qtconsole`  
   `sudo pip3 install asyncqt importlib_metadata pyelftools`  
   `sudo pip3 install --no-deps moteus moteus_gui`  









