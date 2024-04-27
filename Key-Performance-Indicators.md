# Defining Success

In order to measure the success of the Neptune Pink project the following key performance indicators (KPIs) have been developed. Key performance indicators will help the team to reach success in the project.
1. Able to receive AIS signal from nearby marine vehicles
    - Be able to receive all data with RSSI values of at least -70 or more from AIS-2 (162.025 MHz) on the **RADIO RECEIVER**
    - Read data from the AIS-2 Band at a rate of at least once every 25ms.
        - Receive time has been derived from the frequency being divided into 2250 time slots that repeat every 60 seconds as per [ASMA](https://www.amsa.gov.au/page-categories/automatic-identification-system), ensuring that every data packet being sent is read at least once
2. Able to process all relevant data from the **RADIO RECEIVER** without overflow i.e. Can handle a message rate of every 25ms
    - Access the radio data from the **RADIO RECEIVER** 
    - Parse all of the received data, accepting only valid data
    - Package the data to send, including a minimum of: MMSI, Name, Position Coordinates, Heading, Rate of Turn and Speed over Ground.
        - Additional Data that could be packaged: https://help.marinetraffic.com/hc/en-us/articles/205426887-What-kind-of-information-is-AIS-transmitted
    - Publish data via MQTT / Cloud Database
    - Send data via UART to the nrf52840dk
3. nrf52840DK
4. Core M5
5. dwa


If these KPI's have been met the project is to be considered a success. 
