## Moteus Brushless Controller

This section will give a brief overview of the Moteus motor controller, followed by instructions on setting up the motor controller and operating it with simple commands. This guide is intended to be a reference and practical guide for future club members and anyone interested in replicating our motor control system. 

The Turtle-Rabbit drive-train is powered by four Moteus controllers, each controlling a motor encased in a CNC-machined aluminium omniwheel (as of the time of writing this). We opted for the moteus controller for both logistical reasons and its accessibility, given that it is well-supported by Python and C++ libraries on the moteus GitHub repository. It is also easily installed on the Raspberry Pi OS, making it an ideal controller for beginners. 

## Requirements

### Hardware Requirements
- Raspberry Pi 
- Moteus developer kit (or any moteus controller)

### Skills
- Basic understanding of Linux command line (or start learning with this guide)
- Basic familiarity with Python programming

_*Note: Some of the initial setup information, such as the installation commands for Raspberry Pi OS, may be a repetition of the [official moteus documentation](https://github.com/mjbots/moteus/blob/main/docs/getting_started.md). We include it here for completeness*_

This guide assumes that you are starting with a moteus developer kit provided by mjbots. The developer kit is an ideal playground for your initial introduction to moteus, and consists of a single moteus board with a brushless motor. However, the process is basically the same with any moteus controller. 

## Raspberry Pi Installation

We will run through the installation of the moteus python library, initial calibration of the motor, and the sending of basic commands. Open the terminal on your Raspberry Pi OS, then install the moteus library with the following command:

```bash
pip3 install moteus
```

## Installing and Using tview

tview is a graphical application that will allow you to configure settings in the controller's persistent storage. For example, to remove position restrictions that restrict the movement of the motor within a range of -1 <= x <= 1






