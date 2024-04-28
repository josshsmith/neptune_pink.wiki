System Overview (Hardware Architecture - block diagram of the system, Top-level flow
chart of software implementation (mote and PC).
## SYSTEM OVERVIEW BLOCK DIAGRAM
<img width="962" alt="Screenshot 2024-04-28 at 3 46 54 PM" src="https://github.com/josshsmith/neptune_pink/assets/109398410/b64624e9-7bf6-4236-86ce-cc839f508b24">



## AIS RECEIVER SOFTWARE ARCHITECTURE FLOWCHARTS
<img width="386" alt="Screenshot 2024-04-28 at 4 44 09 PM" src="https://github.com/josshsmith/neptune_pink/assets/109398410/825675b0-db12-4403-85c6-124ef423641e">


Brief description of task: This task will be responsible for  from http requests from the Software defined radio which will then be serialised and transmitted to the NRF52840_DK over UART for further processing. 

## PC CONTROLLER
<img width="301" alt="Screenshot 2024-04-28 at 4 46 26 PM" src="https://github.com/josshsmith/neptune_pink/assets/109398410/2e78044f-129a-430b-afc1-6cf6a3fcd892">

Brief description of task: controller makes an sql query to get the most recent ship data for at most the last x number of marine vessels. This data is then serialised and sent to the NRF52840 board via uart.

## BLE TRANSMITTER
<img width="366" alt="Screenshot 2024-04-28 at 4 52 28 PM" src="https://github.com/josshsmith/neptune_pink/assets/109398410/4928e07d-279f-4ee8-a8fd-cdbc9c9d03bf">

Brief description of task: the bluetooth transmitter tasks checks if data is available from a queue. If data is available, the data is placed in a predefined packet format and transmitted over bluetooth.

## NEARBY SHIP VIEWER NODE
<img width="386" alt="Screenshot 2024-04-28 at 4 53 33 PM" src="https://github.com/josshsmith/neptune_pink/assets/109398410/2d231595-1bc7-49a0-8fdb-d0a1d9d59204">

Brief description of task: This cyclic executive runs on the M5CORE2 hardware. The screen is initialised and updated when bluetooth marine data when it is received. On the reception of a bluetooth packet, the marine data is extracted from the packet and the display is updated accordingly. 

## WEB SERVER AND DATABASE CONTROL FLOW
<img width="706" alt="Screenshot 2024-04-28 at 7 41 42 PM" src="https://github.com/josshsmith/neptune_pink/assets/109398410/d5a3b287-b166-457d-a1ab-44c5e9f2f808">

Brief description of task: When a http request is received to add data to the database the existence of the vessels MSSI will be checked. If the MSSI exists the tuple in the database will be updated with new data otherwise a new entry will be created. 

