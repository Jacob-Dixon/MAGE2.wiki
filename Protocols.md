As part of our MAGE 2 project, we needed to define communication protocols over the Xbee, Bluetooth, and IR interfaces. This page details these protocols used in the MAGE 2 system.

#### [Source documentation files can be found here.](https://github.com/Jacob-Dixon/MAGE2/tree/master/Protocols)

## IR
The IR protocol for the MAGE 2 system is a modified version of the Sony protocol that includes Manchester Encoding. The MAGE 2 protocol uses a 38 kHz carrier frequency for sending the IR data. Below are timing charts for this protocol.

![Bit Encoding Chart](https://github.com/Jacob-Dixon/MAGE2/blob/master/Protocols/Bit%20Encoding.png)

![AGC curve for IR receiver used](https://github.com/Jacob-Dixon/MAGE2/blob/master/Protocols/AGC.png)

## Bluetooth
The Bluetooth protocol for the MAGE 2 system is simply a defined packet using a simulated serial port over Bluetooth (a.k.a SPP for Bluetooth 2.0). The hardware on the PIU is compatible with both Bluetooth Classic (BT 2.0) and Bluetooth Low Energy (4.0+), however the Bluetooth protocol specifications for Bluetooth 4.0+ at the time of this project do not include any defined serial method. However serial methods have been implemented on a company-by-company basis, and are therefore subject to incompatibility issues between devices, which is why we suggest using a Bluetooth 2.0 ("Classic") compliant Bluetooth chip in designs for communicating with the PIU.
However, if one does want to communicate with BT;LE with the PIU, they must do one of two things:

1. Purchase an MLDP compliant Bluetooth chip
2. Create their own custom Bluetooth service that simulates serial communication.

The PIU's Bluetooth module is compliant with the current revision of Microchip's MLDP serial service over BT;LE. Using another chip compliant with this service should ensure that serial communication can happen over BT;LE. The second option that does not limit BT 4.0 hardware choices as much is to implement a custom Bluetooth service to handle the data transmission on a project-specific level.

In summary, we highly recommend using a Bluetooth Classic compliant chip in designs for use in the MAGE 2 system, however it is our duty to acknowledge the technical feasibility of using Bluetooth Low Energy as the communication link between the PIU and the student's device, and the PIU software libraries support the Bluetooth Low Energy configuration modes.

## Xbee
The MAGE 2 system uses Xbee's Digi-Mesh protocol as the back-bone communication between the PIU and the server. Abstracted from this protocol, the MAGE system uses a packet communication method outlined below (NEED TO ADD).