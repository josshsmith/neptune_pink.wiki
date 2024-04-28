# Wireless Network Architecture
The overall network topology is a Mobile 'Sensor' Node, containing the Raspberry Pi and RTL-SDR, a Static 'Base' Node, which contains the PC and nrf52840 DK, and a Mobile 'Display' Node, which is the M5 Core 2. 
- The sensor node will gather information and upload it to an online database.
- The base node will view the data from the online database, read it and process the data such that only valuable information is displayed. It will use a custom Bluetooth advertising protocol to communicate this information to the display node.
- The display node will display the received data over Bluetooth communication.

For all physical communication systems, a USB connection is made with a serial UART communication method between these devices. This occurs between the radar receiver and the Raspberry Pi. The Raspberry Pi is expected to read NMEA strings from the RTL-SDR, and the communication between the PC and the nrf52840 DK is expected to be through JSON files. It is expected for all cases to have a data throughput of at minimum 5 signals every 30 seconds.
- The RTL-SDR will communicate all information received to the Raspberry Pi.
- The PC will communicate only the information that is to be displayed, that being the Name, MSSI, Position, and Velocity of the nearest 5 vessels through JSON to the nrf52840 DK.

For the wireless communication systems, either an online database will be used for communication for long distance data transmission, or Bluetooth will be used for short distance transmission. In this case, the sensor node will communicate the raw data by uploading it to an online data base. The PC will be able to access this online data base, which will then be communicated to the nrf52840 DK for Bluetooth advertising to the M5 Core2 using a custom protocol. Again, it is expected for all cases to have a data throughput of at minimum 5 signals every 30 seconds. The PC will be expected to read from the database every 5 seconds to adjust for delays in each of the data occurrences.
- The Raspberry Pi will communicate all information received from the RTL-SDR to the online database.
- The PC will read all information present in the database and will process the data into usable information every 5 seconds.
- The nrf52840 DK will parse all information received to a custom Bluetooth advertising protocol such that all information broadcast is updated and communicated in at maximum 5 seconds.
- The M5 Core2 will display and read all data advertised by the nrf52840 DK using the custom Bluetooth advertising protocol.

# Message Protocol Diagrams
As discussed, we will have 6 major interfaces. Below shows what the process would be for transferring a received signal from the radio all the way to the display. This should only be required to occur 5 times every 30 seconds to meet the KPIs outlined. Below also shows the general network topology
![image](https://github.com/josshsmith/neptune_pink/assets/110216837/458b8133-ef28-44a5-8326-623746803aa3)

# Bluetooth Message Protocol Diagram
The following graphic lays out the intended Bluetooth Packet structure to be sent from the nrf52840 DK to the mobile M5-Core2 Node for the purpose of maintaining a displayable list of currently identified vessels. This packet structure includes all required data fields. 

This will allow the M5-Core2 to update it's displayable list of vessels. The nrf52840 DK will signal removal of a vessel after 3 minutes of no received data by filling all fields trailing the MSSI with 0 bytes. 
![Bluetooth Protocol](https://github.com/josshsmith/neptune_pink/assets/141880788/bd6343d1-1138-4514-97ea-916304827984)

