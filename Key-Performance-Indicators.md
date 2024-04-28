Note: These objectives need to be made into quantifiable / measurable results to be an appropriate KPI.

# Defining Success

In order to measure the success of the Neptune Pink project the following key performance indicators (KPIs) have been developed. Key performance indicators will help the team to reach success in the project.
1. The RTL-SDR is able to receive and communicate a minimum of 5 AIS signals every 30 seconds in a high traffic marine environment
2. Able to process all relevant data from the RTL-SDR without overflow i.e. Can handle a message rate of every 25ms
    - Access the radio data from the RTL-SDR 
    - Parse all of the received data, accepting only valid data
    - Package the data to send, including a minimum of: MMSI, Name, Position Coordinates, Heading, Rate of Turn and Speed over Ground.
        - Additional Data that could be packaged: https://help.marinetraffic.com/hc/en-us/articles/205426887-What-kind-of-information-is-AIS-transmitted
    - Publish data via MQTT / Cloud Database
    - Send data via UART to the nrf52840dk
3. Use the nrf52840 DK Board to receive and distribute the processed data
    - Receive packaged data from the Raspberry Pi through UART
    - Retain an internal set of data to be transmitted to display devices
    - Use Kalman filter to effectively predict the next data packet received from the AIS
    - Upload all packaged data to a Cloud Database / using MQTT
    - Effectively broadcast all necessary data to display via Bluetooth
4. Use the M5 Stack Core 2 to display important text information of the closest 
    - Receive data from the nrf52840DK via MQTT / Cloud Database
    - Display the information of the closest AIS signal.
    - Display position, rotation, ground speed, and angular velocity.
5. PC Display
    - Receive data from the nrf52840DK via Bluetooth
    - Run a graphical application to track the nearest 5 AIS Signals
    - Display position, rotation, ground speed, and angular velocity.

If these KPI's have been met the project is to be considered a success. 
