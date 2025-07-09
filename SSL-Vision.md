# SSL Vision Overview
SSL vision is the shared vision system that is used for RoboCup Small Size League. Check out the [original paper](https://www.cs.cmu.edu/~mmv/papers/09robocup-sslvision.pdf) for more information on SSL vision. The Github Repo including a wiki for SSL vision can be found [here](https://github.com/RoboCup-SSL/ssl-vision).

Table of contents:
- [Opening the SSL Vision Software, Graphical Client and Terminal Client](https://github.com/WSU-TurtleRabbit/WSU-TurtleRabbit.github.io/wiki/SSL-Vision#opening-the-ssl-vision-software-graphical-client-and-terminal-client--openssl)
- [Coordinate System](https://github.com/WSU-TurtleRabbit/WSU-TurtleRabbit.github.io/wiki/SSL-Vision#coordinate-system-cosy)
- [Field Configuration](https://github.com/WSU-TurtleRabbit/WSU-TurtleRabbit.github.io/wiki/SSL-Vision#field-configuration)
- [Camera Calibration](https://github.com/WSU-TurtleRabbit/WSU-TurtleRabbit.github.io/wiki/SSL-Vision#camera-calibration)
- [Colour Segmentation](https://github.com/WSU-TurtleRabbit/WSU-TurtleRabbit.github.io/wiki/SSL-Vision#colour-segmentation)
- [Image Capture Settings](https://github.com/WSU-TurtleRabbit/WSU-TurtleRabbit.github.io/wiki/SSL-Vision#image-capture-settings)
- [SSL Vision Output JSON](https://github.com/WSU-TurtleRabbit/WSU-TurtleRabbit.github.io/wiki/SSL-Vision#ssl-vision-output-json)
- [Troubleshooting](https://github.com/WSU-TurtleRabbit/WSU-TurtleRabbit.github.io/wiki/SSL-Vision#troubeshooting)
- [Coordinate System Transformation](https://github.com/WSU-TurtleRabbit/WSU-TurtleRabbit.github.io/wiki/SSL-Vision#coordinate-system-transformation)

# Opening the SSL Vision Software, Graphical Client and Terminal Client  
First change to the ssl-vision directory with ```cd ssl-vision``` starting from the home directory.

**SSL vision software**: This is used for calibration, changing settings, etc. Type ```./bin/vision -s``` to start the software with image capturing, ```./bin/vision``` to start the software without image capturing.

**Graphical client**: This shows you the detected robots and balls in a graphical interface. Type ```./bin/graphicalClient```.
![VisualClientGUI](https://github.com/WSU-TurtleRabbit/WSU-TurtleRabbit.github.io/assets/132068664/a5f0de2d-8cb7-4751-b791-0d6df71a421b)

**Terminal client**: This return the json output for every frame which includes information about the current frame, detected balls, detected robots, etc. Type ```./bin/client```. The output looks like [this](https://github.com/WSU-TurtleRabbit/WSU-TurtleRabbit.github.io/wiki/SSL-Vision#ssl-vision-output-json) for every single frame which it receives.

# Coordinate System 
In this image you can see how the coordinate system is defined. All coordinates are given in milimeters. The control point positions are needed for the camera calibration. See in the camera calibration section below. 
<img width="1023" alt="Field_coord" src="https://github.com/WSU-TurtleRabbit/WSU-TurtleRabbit.github.io/assets/132068664/6c1a8433-4744-411c-9017-b110c7cb9128">

# Field Configuration
Set the field configurations. They are necessary for the camera calibration. Field configuration can be found in the SSL vision data tree on the left hand side under "Global/Field Configuration". Note: all measurements are in milimeters. 
* Field length: 5040mm
* Field width: 2760mm
* Line thickness: 50mm
* Number of Line Segments: 5
* Number of Arcs: 0

# Camera Calibration
### 0. Check visualization options
In the visualisation options ("Thread 0/ Image Capture/ Visualization") check the "camera calibration" and "camera calibration result" options.

![Camera_calibration](https://github.com/WSU-TurtleRabbit/WSU-TurtleRabbit.github.io/assets/132068664/674b04bb-6ff2-4994-be9a-783d8e6e9ff2)
### 1. Reset
Select the camera calibration tab on the right hand side and click the "Reset" button. 
### 2. Update control points
It is important that the number of line segments and the number of arcs are correct before updating the calibration points. Click the "Update calibration points" button. The four calibration points change their displayed coordinates accordingly. Move the calibration points so they are placed according to their displayed coordinates. To move the calibration points simply drag and drop them in the camera image. For our setup with five line segments and no arc the four control points are the four corners of the field. The control point with the coordinate (-half of the field length, - half of the field width) goes in the left upper corner of the field. Not that the field dimensions are measured from the outside of the field lines. Meaning that the control points should be on the outer corners of the field lines. Zoom in and adjust the control points in such a way that the corner of the field line is in the center of the control point square. Correct placement is cruial when you want the SSL vision output coordinates for robot and ball detection to match the actual coordinates on the field!
### 3. Initial calibration
Once the calibration points are placed click the "Do initial calibration" button. The red field lines should align with the field. 
### 4. Improve initial calibration
Next drag the camera height (in our case this is 2690mm) and the distortion slider until the calibration results (red lines) approximate the actual field lines. Click on "Do initial calibration" to update the calibration. Repeat until the calibration looks good. 
If the distortion slider distorts the image in the wrong way change the principal point of the camera ("Thread 0/Camera Calibrator/Camera Parameters") the principal point x and principal point y should be the pixel coordinates of the camera. So probably in the middle of field. However, this should in theory not be necessary as the calibration sets the principal points automatically. 
### 5. Additional calibration points
In addition to the four corner points SSL vision also uses points on the field lines for calibration. It detect the field lines automatically using basic edge detection. In the list of visualisation options check the "Detected edges" option. Now use the "Line search corridor width" slider so the the field lines are within the shown search corridor. Then click on "Detect additional points". 
### 6. Full calibration
There should now be a bunch of points marked along the field lines. Now click on the "Do full calibration" button. 
### 7. Refine
If necessary the last two steps can be repeated with a smaller corridor the improve the calibration results. 

# Colour Segmentation
The robot and ball detection is done by the SSL vision software. It does so by colour thresholding. For that we need to populate a LUT (look up table). Go to the "Auto Color Calibration" tab on the right hand side. 
![AutoColorCalibration](https://github.com/WSU-TurtleRabbit/WSU-TurtleRabbit.github.io/assets/132068664/bb90a01d-c0eb-4020-9cc9-cb14d7903aa8)

Select a colour from the list on the right hand side (for example green) and click on sample points in the camera view where this colour can be seen. The field green does not need to be selected, also cyan is not used. Do this for all colours. It may be helpful the more the robots to different positions on the field for the colour sampling as there might be different lighting conditions.

You need to click "Update LUT" to update the thresholded image. The thresholded image is shown, when you turn on the "Thresholding" option from the visualisation options list. That can help to refine the LUT. When the thresholding is not good yet select more sample points. 

Furthermore, there is the "blob" option in the visualisation list. This shows you the detected blobs (e.g. a marker, the ball, etc.) as bounding boxed around the blobs.  

# Image Capture Settings
Camera settings can only be changes when the camera is not currently capturing! So either click "stop" or open the SSL vision GUI with ```./bin/vision``` without the "-s". The camera settings can be found at "Thread 0/Image Capture/ Video 4 Linux/ Capture Settings".

### Zed 2 camera
* Resolution: 
  * width: 2560
  * height: 720
* Frame rate: 60
* Pixel format: YUYV

### other camera
* Resolution:
  * width:
  * heigth:
* Frame rate: 60
* Pixel format: MJPEG

# SSL Vision Output JSON
Example output from the SSL vision client for one frame:
`{"frame_number":707,"t_capture":10.783568999999993,"t_sent":10.783568999999993,"camera_id":3,"balls":[{"confidence":0.95492375,"x":0,"y":0,"pixel_x":0,"pixel_y":0}],"robots_blue":[{"confidence":1,"robot_id":0,"x":-1499.9639,"y":1120,"orientation":0,"pixel_x":-1499.9639,"pixel_y":1120},{"confidence":1,"robot_id":1,"x":-1499.9639,"y":1.9834129e-11,"orientation":-0,"pixel_x":-1499.9639,"pixel_y":1.9834129e-11},{"confidence":1,"robot_id":3,"x":-549.9639,"y":4.5318516e-11,"orientation":-0,"pixel_x":-549.9639,"pixel_y":4.5318516e-11},{"confidence":1,"robot_id":4,"x":-2499.9639,"y":8.739209e-11,"orientation":-0,"pixel_x":-2499.9639,"pixel_y":8.739209e-11},{"confidence":1,"robot_id":5,"x":-3599.9639,"y":4.5971272e-11,"orientation":-0,"pixel_x":-3599.9639,"pixel_y":4.5971272e-11}]}
{"frame_number":708,"t_capture":10.800235999999993,"t_sent":10.800235999999993,"camera_id":0,"balls":[{"confidence":0.952645,"x":0,"y":0,"pixel_x":0,"pixel_y":0}],"robots_yellow":[{"confidence":1,"robot_id":0,"x":1497.5712,"y":1120,"orientation":3.1415927,"pixel_x":1497.5712,"pixel_y":1120},{"confidence":1,"robot_id":1,"x":1497.5712,"y":-1.2529437e-12,"orientation":3.1415927,"pixel_x":1497.5712,"pixel_y":-1.2529437e-12},{"confidence":1,"robot_id":3,"x":547.5712,"y":9.41912e-12,"orientation":-3.1415927,"pixel_x":547.5712,"pixel_y":9.41912e-12},{"confidence":1,"robot_id":4,"x":2497.5713,"y":6.193469e-12,"orientation":-3.1415927,"pixel_x":2497.5713,"pixel_y":6.193469e-12},{"confidence":1,"robot_id":5,"x":359`

`"balls"`: Provides information about the detected balls. For each detected ball the confidence, the x and y coordinates in the field coordinate system and the pixel position are given.

`"robots_blue"`: Provides information about the detected robots playing in the blue team. For each detected robot the confidence, the robot id (based on pattern), the x and y coordinates in the field coordinate system, the orientation and the pixel position are given. 

`"robots_yellow"`: Provides information about the detected robots playing in the yellow team.

# Troubeshooting
### The camera is not shown in the thread
Type ```v4l2-ctl --list-devices``` in the terminal. Is the camera listed at all? If not, try unplugging and reconnecting the USB cable of the camera (at PC), try unplugging and reconnecting the USB cable's power source, try restarting the PC, try unplugging and reconnecting the USB cable of the camera (at ceiling). 

### The ball is not stable
It seem to detects balls everywhere. Try to increase the min_blob_area so not every tiny speckle of orange gets detected as a ball.

### Frame rate and/or resolution are not supported -> program crashes
- Stop the image capture and change settings
- If the program has crashed because of it and crashes every time you try to restart it try to open it not with ```./bin/vision -s``` but with ```./bin/vision```. Not it is not capturing and you can change the resolution and frame rate

### Thresholding looks good but no robots are detected
Increase the max maker area. This is the marker area in pixels. When the resolution of the image increases the number of pixels of the markers increases aswell. You can find the setting for the max marker area at "Global/Robot Detection/ Pattern/ Center Marker Setting". For Zed2 a max width and height of 500 pixels and a max area of 1000 pixels seems to work. 

### The client field GUI field does not match the real positions
A way to fix this is to check the distortion of the field calibration, if the distortion is off it will usually lead to the SSL vision client field perception of the relative positions of the clients being warped, furthermore incorrect distortion can also change the id of the robot at certain angles. 

### Robots or balls unstable when near the edges of the field 
This phenomenon usually occurs when the wild robot or ball is near the white lines, as sometimes the colors from the markers get confused as part of the white line, this will make certain colors unstable when near the line, resulting in the robot ID flickering or generally being unstable on the GUI. YOU can fix this by using <clear> or YUV calibration to get rid of the colors on the while line will make your robot detection more stable through the edges. 

# Coordinate System Transformation
The SSL vision client outputs the position and orientation of the detected robots. Furthermore, it outputs the position of the detected balls. The position is given in coordinates in the field coordinate sytem. The origin is in the center of the field as can be see in the image [here](https://github.com/WSU-TurtleRabbit/WSU-TurtleRabbit.github.io/wiki/SSL-Vision/#coordinate-system). All distances are given in milimeters. 

It is possible to transform the position of for example the ball from the field coordinate system to the local coordinate system of any of the robots. The following section will describe how this can be done. 

![coord_system_transformation](https://github.com/WSU-TurtleRabbit/WSU-TurtleRabbit.github.io/assets/132068664/9f146812-3aa2-4785-ab0c-1c8bc72c0696)

Transformation of the coordinate systems can be done using a transformation matrix. A transformation matrix combines rotation (rotate the coordinate systems around its origin) and translation (shifting the coordinates systems origin). It looks like this:
```
def transformation_matrix(p):
    '''
        input:
            p: robot pose (x, y, theta)
        output:
            transformation matrix (rotation and translation)
    '''

    p[2] = p[2] - pi/2

    c = np.cos(p[2])
    s = np.sin(p[2])

    transformation_matrix = np.array([
        [c, -s, p[0]],
        [s,  c, p[1]],
        [0,  0,    1]
    ])

    return transformation_matrix
```

The transformation matrix can be applied like that:
```
def world2robot(w, p):
    '''
        input:
            w: position in the world coordinate system (x,y)
            p: robot pose (x, y, theta)
        output:
            r: position in the robot coordinate system (x,y)
    '''
    trans_matrix = inv(transformation_matrix(p))
    w = np.append(w, 1) # (x,y,1)

    r = np.dot(trans_matrix, w)[:2]

    return r

def robot2world(r, p):
    '''
        input:
            r: position in the robot coordinate system (x,y)
            p: robot pose (x, y, theta)
        output:
            w: position in the robot coordinate system (x,y)
    '''
    trans_matrix = transformation_matrix(p)
    r = np.append(r, 1) # (x,y,1)

    w = np.dot(trans_matrix, r)[:2]

    return w
```

Note: A rotation matrix assumed that the angle is measures between the two y axes of the differnt coordinate systems. Because of how the robot coordinate system is defined in out case SSL vision outputs the angle between the x axis of the field/world coordinate system and the y axis of the robot coordinate system. To account for that we do ```p[2] = p[2] - pi/2```.

Further reading: If you want to see how a transformation matrix works check out this [website](https://articulatedrobotics.xyz/5-transformation_matrices/). Scroll down to the Geogebra section and play around with the parameters. 