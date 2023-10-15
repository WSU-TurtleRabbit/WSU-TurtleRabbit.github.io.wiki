## Moteus Brushless Controller

This document will first give a concise list of instructions to install the moteus library on Raspberry Pi OS for those who need a quick reference. It will then explain the steps in further detail. 


## Requirements

### Hardware Requirements
- Raspberry Pi 
- Moteus brushless controller
- Internet connection (WSU students: use your iPhone hotspot)

## Quick Instruction List

1. **Update Package List**:  
   Run `sudo apt update` in the terminal.
   
2. **Install moteus Library**:  
   Execute `pip3 install moteus`.

3. **Install tview**:  
   `sudo apt install python3-pyside2* python3-serial python3-can python3-matplotlib python3-qtconsole`  
   `sudo pip3 install asyncqt importlib_metadata pyelftools`  
   `sudo pip3 install --no-deps moteus moteus_gui`  









