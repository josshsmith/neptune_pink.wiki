# Project Status

### Throughout the life of the project the following key progress milestones occurred:

## 23/04/24 
- Neptune Pink team formation and selected Marine Vehicle Tracking project to be undertaken. (Co.4)
- Sensors and devices that are to be used have been identified as RTL-SDR, Raspberry Pi, nrf52840, M5, and PC for mobile app
- KPIs have started to be formed
- Research has begun

## 27/04/24
- https://www.amsa.gov.au/page-categories/automatic-identification-system
  - AIS holds two frequencies, 161.975 MHz and 162.025 MHz
  - AIS Transmitter power is less than 100W
- Transmitter range mostly depends on position of antenna, which for small boats is typically a maximum of 9km range at sea level for a 25W radio https://www.radioddity.com/blogs/all/how-far-will-a-radio-transmit
- Expected AIS information is at best going to be 15 nautical miles https://help.marinetraffic.com/hc/en-us/articles/203990918--What-is-the-typical-range-of-the-AIS 
- Updated draft of objectives to use to develop KPIs
- Add Sensor Integration information
- Add Message Protocol Diagram for Wired and Wireless Communication

## 28/04/24
- Finalised KPIs for Milestone
- Updated Message Protocol Diagram
- Add Project Description and Algorithm Options

## 30/04/24
- Received the Raspberry Pi and Radar from Matt
- Shown that it can be used with a battery pack and can connect to a hotspot such that the radar is mobile
- Starting progress on the communication between nrf52840dk and advertising set
- Investigation into packing and transmitting JSON files between PC and nrf52840dk

## 02/05/24
- Using newly developed knowledge of PHP and mysql, the marine vessel database and web server has been implemented locally (localhost). 
- Next steps are to move onto web hosting service.

## 05/05/24
- Tried several free web hosting services with no success. Current issue is that free websites do not support Cross Origin Resource Sharing
(CORS) which will not allow post requests to be made from embedded devices.
- Workaround: Use a paid, more feature complete service that supports CORS.

## 07/05/24
- Implementation of the AIS-catcher on the radio receiver
- Trial and implemented AIS-catcher, receiving a packet from the radio

## 08/05/24
- Setup server using hostinger to host website. First tests at making get and post requests from a python client are successful.

## 12/05/24
- Finalized the continual updates from the server to the PC of the latest received messages
- Implemented the packaging of the JSONs appropriately and transfer to the nrf52840dk, receiving via uart
- Further developed the radio receiver to be able to access the data from AIS catcher and upload the data to the server

## 15/05/24
- Developed process for receiving data from the server to PC
- Updated JSON sending library to send and encode data from the PC to the nrf52840
- Convert string representation of JSON to usable data
- Developed bluetooth communication method between the nrf52840dk and the M5

## 17/05/24
- After testing both extended and normal Bluetooth advertising over the last few days, finalised an appropriate protocol to send data via advertising
- Received successfully on the M5Core2 (mobile node)

## 18/05/24
- Display of mobile node is finalized and robust, using buttons to access the 4 most recent vessel updates
- Finalised the uploading of the radio data to the server
- Further testing of the radio receiver in practice

## 19/05/24
- Established significant unreliability of provided hardware to capture signals. Antenna provided estimated to be ~4x too short for required frequencies. 
- Significant testing with longer antenna unable to provide reliable results, with fragmented messages detected on occasion. Further investigation into provided SDR chip required. Mock data generated in order to demonstrate all other functionality. 
