This page details the different hardware components of the PIU

##PIU main board

##PIU Front I/O

_Front_

_Back_

This board serves 3 functions:
* Give the player their status via the health bar
* Let other players know what team a player is on via the Team LED
* Receive IR from the forward direction.

This board has a I^2C connection directly to the PIU main board. On the Front I/O board is an LTC3220 chip, which takes commands on the I^2C line and writes two up to 18 LED channels. In our case, we used 4 RGB LED's (12 channels), Team LED (3 channels) and Power LED (1 channel) for a total of 16 out of 18 possible channels. 

##Haptic Feedback
There are two different versions of this board, depending on what components are populated. The first Version has the haptic motor circuity installed, and is capable of receiving IR as well as driving the motor to give players feedback if they have been "hit".

The second version only contains the IR receive hardware. From the picture, you can see that this version takes a lot less components.

##Distribution board
This is a very simple board, the only components it includes is a green LED and current limiting resistor. Otherwise, it is pass-through headers that go from the PIU connector (7 pin) to the left and right (4 pins each) and the back connector (3 pins). The back connector is one connector short because it does not include support for a haptic feedback motor.