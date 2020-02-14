## Though incomplete, this Google Doc still contains valuable information
**https://docs.google.com/document/d/1DTo-fxBnDJtGpfxMGfR2AI0BkNbpxIWg-PE5GVjonrU/edit?usp=sharing**

## RoboRIO
![](https://mililanirobotics.gitbooks.io/frc-electrical-bible/content/roboRIO/roboRIO.png)
The roboRIO is the brain of any robot. Code is uploaded to the roboRIO through either the ethernet port, or through a USB connector. There are several ports on the roboRIO that take various inputs and outputs. Conveniently enough these are well labeled on the roboRIO, and in the above diagram.
#### Resources:
[Manual](http://www.ni.com/pdf/manuals/374474a.pdf)
[Specifications](http://www.ni.com/pdf/manuals/374661a.pdf)

### Network Node:
A connection point that can receive, create, store, or send data along distributed network routes.
### PWMs:
PWMs are where speed controllers connect to the roboRIO.
### DIOs:
DIO stands for digital input output. These ports are how limit switches and three way switches can be read. 
### CAN:
This is where encoders are plugged in. Sometimes a bus is attached to allow for multiple encoders.
## Relay Control/Relay Outputs:
Relay outputs are used for on/off control of motors or other mechanisms. 
### Analog Inputs:
Analog inputs sample the analog channels in a round robin fashion and then average the samples to provide the value that is used by the program.
### SPI (Serial Peripheral Interface):
Used for interfacing with certain sensors like the Gyro.
### FC Port (Fibre Channel):
A hardware pathway into and out of a node that performs data communications over a FC channel.
### RSL (Robot Signal Light):
Acts as a signal to whether the robot is connected to the FCS, in teleop mode
## Radio / Bridge
![](https://s3.amazonaws.com/screensteps_live/image_assets/assets/000/295/302/original/b23f2b0c-053e-43cc-b7b0-dcd259993955.png?1483918602)
The radio, or bridge as it sometimes called, is the communication device for the Robot. The bridge emits a WiFi signal. Before doing anything else, it is necessary to image your radio, in similar fashion to the roboRIO.
#### Resources:
[Purchase Page](https://www.andymark.com/products/open-mesh-om5p-ac-dual-band-1-17-gbps-access-point-radio)
## VictorXP / VictorSPX
![](https://www.vexrobotics.com/media/catalog/product/cache/1/image/9df78eab33525d08d6e5fb8d27136e95/2/1/217-9090.jpg)
The Victor SP is the most used speed controller. Speed controllers connect to motors, and as the name suggests, control the speed of the motors. These are plugged into a PWM slot in the motherboard, and receive signals from there.