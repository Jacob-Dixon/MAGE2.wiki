##MAGE 2 Server

The server for the MAGE 2 system is a free standing windows application built in visual studio. It uses a physical link to the PIU devices via XBEE's digimesh modules. 

The server is the primary "brain" of the MAGE 2 system. It keeps track of all of the game settings, gameplay, player status, IR events, and configuration user interface.

Additionally, the PIU's can be updated OTA (over the air) through a utility called mageload, which will allow program binaries to be sent via Xbee.

###[MAGE 2 Server Source Repository](https://github.com/cjvaughter/MAGE2_Server)