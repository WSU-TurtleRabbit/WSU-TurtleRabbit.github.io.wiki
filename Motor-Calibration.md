CreatedOn: 2024-05-04 - 19:46:12 ,
LastMod: 2024-05-04 - 23:55:34 ,
Author: Emma ,
Last Edited: Emma ,


# Motor Calibration

To Calibrate Motor please make sure you are using the Nvidia Jetson or a raspberry pi with a tview and moteus tool available.

## Step 1 : Installing moteus tools

To Install tview : 
```shell 
sudo apt install python3-pyside2* python3-serial python3-can python3-matplotlib python3-qtconsole   
sudo pip3 install asyncqt importlib_metadata pyelftools  
sudo pip3 install --no-deps moteus moteus_gui
```

To access tview please use: 
```shell
sudo tview
```
the tview application will then pop up on the screen
*be aware that if you're using raspberry pi 4, the active HDMI port should be `0`*

## Step 2 : Connecting
After you have confirmed that `tview` has been installed, you can then connect the power to motor and `fdcan` cable to the motor.

## Step 3 : Accessing Motor
To check the target number of you device please access `moteus_tool console`. 
Please use : 
```shell
sudo moteus_tool --console
```
If everything is connected normal, you will have no issues at all, and it will get back to you stating : 

Target : <id_number> | E.g. Target : 1

otherwise, you can just exit with `ctrl - c`, `enter`.

--- 

### step 3.1 change id of the moteus motor 

if the Target id is not what you wanted, you can change it with the following : 
```shell
conf set id.id <newID> | e.g. conf set id.id 2 
```
*this matters for the fdcan port you are connecting to.*

Next, use `ctrl - C` and press `enter` to exit.

Afterwards, you will have to access the `moteus_tool console` (see above) again, and enter the following : 
```shell
conf write
```
and use `ctrl - c`, `enter` to exit

The ID should now be updated 

---

## Step 4: Flashing the motor

This process is only required if you are using a new motor or for some reason you would like to flash it again.

### Step 4.1: Obtaining Flash file
To carry out flashing file, make sure that you have installed the latest [^1]

1. Go to [mjbots > moteus > releases](https://github.com/mjbots/moteus/releases) on GitHub. 

2. Select and download the newest `.elf` file with the word `moteus`.

### Step 4.2 : flashing via terminal.  
Now you can flash it by input the following in the terminal console. 
```shell 
sudo moetus_tool --target <id> --flash < path to ".elf" file>
```
[^2]
if successful, you should be able to see the next line with the word `cfg` somewhere in the terminal. It will tell you the file size and displaying alternating number values. [^3]

Now your motor has been flashed !

---

## Step 5 : Calibrating the motor 

To make sure that the motor is operating as intended and react in response to the moteus controller board, calibration is necessary. [^4]

### Step 5.1 : Give motor space to spin
> [!warning]
> This process requires the motor to be lifted. *MOTOR WILL SPIN in various speed*

[^5]
Now that you have been warned, I assumed that you have found something to keep the motor free from obstacles :).[^6] 

### Step 5.2 : Run the command
Please run the following in the Terminal Console
```shell
sudo moteus_tool --target <id> --calibrate
```
 
### Step 5.3 : Await for completion

Now, the wheel will start spinning at various speed. 

**PLEASE DO NOT TOUCH THE WHEEL**

and when it stops, the terminal should feed you a bunch of values.

Now, your calibration is complete ! 

---

## Step 6 : Update Default settings
**This step is necessary**
Since the default setting will introduce you a lock in position, we will have to free it. [^7]

### Step 6.1 : Go to `tview`
To change any default settings or view current settings, you will have to access `tview`
```shell
sudo tview --target <id> 
```

### Step 6.2 : Change config
Please change the following by copy and pasting each line separately
```shell
conf set servopos.position_min nan
conf set servopos.position_max nan
conf set servo.default_velocity_limit 15
conf set servo.default_accel_limit 5
conf write
```

**Make sure that everything is typed exactly the same before you pressed `enter`** [^8] 
afterwards, restart `tview` and your values will be updated. 

---

## Step 7 : Double checking

To make sure that everything is done correctly, please close your existing termina and start a new terminal window. 

### Step 7.1 : Run `tview`
```shell 
sudo tview --target <id>
```
this should pop up the `tview` without any issues [^9]

### Step 7.2 : Run motor motion command :
please type the following in the `tview` console command 
```shell
# runs motor at velocity = 1, torque = 1
d pos nan <velocity> <torque>
# Example
d pos nan 1 1

# use the following 2 to test acceleration and velocity limit
d pos nan 5 1 # Get the motor started
d pos nan 15 1 # see motor accelerated slowly reaching velocity 15
d pos nan 30 1 # see motor remain at the same velocity = 15

# stops motor and resets all faulty stages
d stop
```

if everything is completed without any problem, you are good to go. [^10] 

# Calibration is now completed ! 

---

[^1]: why ? This is because, this allows the moteus controller board to operate with the newest moteus library from mjbots :)

[^2]: To know your path to the file, you will have to navigate the files and click around to see if you found the `.elf` file. By default, it should be within the `Downloads`. folder. If you got lost, please seek help from others.

[^3]: If that did not happen, please make sure that you are able to access your motor via  `tview` or `moteus_tool --console`. Otherwise, check your `fdcan` and `power` connections

[^4]: Well, technically you won't be here if you are not calibrating the motor right?

[^5]: The motor needs space so that it can spin freely and it doesn't injure or damage itself.

[^6]: Or you will get an angry Oliver chasing after you. 

[^7]: PS : I have no idea, probably safety reasons. 

[^8]: Otherwise, take a screenshot and please let Oliver or Darpan or Emma know

[^9]: Otherwise, check your connection to motor again or run `moteus_tool --console` to check for `Target id`

[^10]: Otherwise, please go through the above steps and see where you think you have potentially done wrong. Afterall, only you know the problem since you're the person carrying out the operation :). 
