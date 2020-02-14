## RoboRIO
![](https://mililanirobotics.gitbooks.io/frc-electrical-bible/content/roboRIO/roboRIO.png)
The roboRIO is the brain of any robot. Code is uploaded to the roboRIO through either the ethernet port, or through a USB connector. There are several ports on the roboRIO that take various inputs and outputs. Conveniently enough these are well labeled on the roboRIO, and in the above diagram.
#### Resources:
[Manual](http://www.ni.com/pdf/manuals/374474a.pdf)
[Specifications](http://www.ni.com/pdf/manuals/374661a.pdf)
/***
| ____________ | __Power__ | __________ |
|-------------|------------|------------|
| Cat         | Soccer     | Apple      |
| Cat         | Soccer     | Apple      |
| Cat         | Soccer     | Apple      |
| Cat         | Soccer     | Apple      |
***/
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
#### Resources:
[Manual](https://first.wpi.edu/FRC/roborio/release/docs/java/edu/wpi/first/wpilibj/VictorSP.html)
[SP Manual](https://www.ctr-electronics.com/downloads/pdf/Victor-SP-Quick-Start-Guide.pdf)
[SPX Info Sheet](https://content.vexrobotics.com/vexpro/pdf/VictorSPX-InfoSheet-20171129.pdf)
[SPX Purchase Page](https://www.vexrobotics.com/217-9191.html)
## Talon SRX:
![](https://www.vexrobotics.com/media/catalog/product/cache/1/image/9df78eab33525d08d6e5fb8d27136e95/2/1/217-8080.jpg)
The Talon SRX is the secondary speed controller. The primary difference between the Talon and the Victor is that the Talon has an attached encoder (see encoders).
#### Resources:
[Manual](http://www.ctr-electronics.com/Talon%20SRX%20User's%20Guide.pdf)
[API](https://first.wpi.edu/FRC/roborio/release/docs/java/edu/wpi/first/wpilibj/Talon.html)
[CTR API](http://www.ctr-electronics.com/downloads/api/java/html/classcom_1_1ctre_1_1phoenix_1_1motorcontrol_1_1can_1_1_talon_s_r_x.html)
[Purchase Page](https://www.vexrobotics.com/217-8080.html)
## Pneumatic Control Module
![](https://www.vexrobotics.com/media/catalog/product/cache/1/image/9df78eab33525d08d6e5fb8d27136e95/2/1/217-4243.jpg)
The pneumatics control module is similar to the voltage regulator module in appearance, however, it serves a different purpose. The PCM is the hub for Pneumatic elements (solenoids).
#### Resources:
[User's Manual](http://www.ctr-electronics.com/PCM%20User's%20Guide.pdf)
## Voltage Regulator Manual
![](https://mililanirobotics.gitbooks.io/frc-electrical-bible/content/PDP/vrm.png)
The voltage regulator module is a DC to DC converter that is capable of both boost and buck voltage regulation. The VRM also provides access to different constant voltages for custom sensors, cameras, or applications. 
#### Resources:
[User's Manual](http://www.ctr-electronics.com/VRM%20User's%20Guide.pdf)

``` https://docs.google.com/document/d/1DTo-fxBnDJtGpfxMGfR2AI0BkNbpxIWg-PE5GVjonrU/edit?usp=sharing
```