As part of our MAGE 2 project, we needed to define communication protocols over the Xbee, Bluetooth, and IR interfaces. This page details these protocols used in the MAGE 2 system.

#### [Source documentation files can be found here.](https://github.com/Jacob-Dixon/MAGE2/tree/master/Protocols)

## IR
The IR protocol for the MAGE 2 system is a modified version of the Sony protocol that includes Manchester Encoding. The MAGE 2 protocol uses a 38 kHz carrier frequency for sending the IR data. Below are timing charts for this protocol.

<img src="https://github.com/Jacob-Dixon/MAGE2/blob/master/Protocols/Bit%20Encoding.png" width="800" />
<img src="https://github.com/Jacob-Dixon/MAGE2/blob/master/Protocols/AGC.png" width="350" height="350" />

## Bluetooth
The Bluetooth protocol for the MAGE 2 system is simply a defined packet using a simulated serial port over Bluetooth (a.k.a SPP for Bluetooth 2.0). The hardware on the PIU is compatible with Bluetooth Classic (BT 2.0) only , do to the lack of a unified serial protocol over Bluetooth 4.0 at the time of this project. The PIU PCB does support a RN4677 bluetooth module footprint for Bluetooth 4.0+ support later on. At this time we suggest reference weapon designs use a Bluetooth 2.0 ("Classic") compliant Bluetooth chip in designs for communicating with the PIU.


## Xbee
The MAGE 2 system uses Xbee's Digi-Mesh protocol as the back-bone communication between the PIU and the server. Abstracted from this protocol, the MAGE system uses a packet communication method outlined below (NEED TO ADD).