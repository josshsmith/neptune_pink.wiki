What sensors are used? What type of data is required? How are the sensors integrated?

# Sensor Integration - Overview
Sensor Integration is a vital part of all projects as it is produces the underlying data that all IoT systems require. Without appropriate, reliable sensor integration an IoT system will suffer severely. 

Fortunately for the project, the AIS is a dedicated and strict system that enables the reliable tracking of marine vehicles. Through the medium of very high frequency radio waves (161.975 MHz for AIS1, and 162.025 MHZ for AIS2), marine vehicles must consistently broadcast information about themselves to receivers. As such, only one sensor will be required to meet the requirements as outlined by Cobolt-4 and the KPIs - a radio receiver. The radio receiver will allow for tracking of nearby marine vehicles, often with a high data reliability from the dedicated broadcasting systems aboard. 

****

## Radio Receiver - RTL-SDR
The RTL-SDR radio receive is a Software Defined Radio (SDR) that allows for the abstracted reading of data from various radio frequencies. It can be connected to various devices via a USB-A connection and listen to data transmitted on multiple frequencies. For the AIS system, only frequencies 161.975 MHz and 162.025 MHz will be required. The radio receiver will receive the data transmitted through the AIS as a package, which can then be read by the device the receiver is attached to and interpreted as required. Therefore the sensor will be connected to a USB-A compatible device, either a Raspberry Pi or PC, and the data will be read and processed from this point.

TO BE ADVISED: The level of abstraction the RTL-SDR has access to is largely unknown. However, it appears not viable to undertaking the demodulating and reading process from scratch. Using and referencing either the [AIS-Catcher](https://github.com/jvde-github/AIS-catcher) or implementing a lower-level [gnuradio](https://www.gnuradio.org/) in python may be the best option, depending on what existing software we are allowed to use.

## AIS Data Protocol
The exact AIS data protocol will need to be investigated further once the team has access to the RTL-SDR. However, the information and frequency that is sent from each transponder is known. 

The data can be split into two types: **Dynamic Data** and **Static Data**

**Dynamic Data**
- The Maritime Mobile Service Identity Number (MMSI) - Unique Identification Number
- AIS Navigation Status - A manual flag set by the crew to indicate what is currently occurring on the vessel. See [here](https://help.marinetraffic.com/hc/en-us/articles/203990998-What-is-the-significance-of-the-AIS-Navigational-Status-Values)
- Rate of Turn - Indicating whether it is to the right or left, up to 720 degrees per minute
- Speed over Ground - The speed of the vessel up to 102 knots, with a 0.1-knot resolution
- Position Coordinates - A set of latitude and longitude coordinates with up to 0.0001 minutes of accuracy
- Course over Ground - The angle at which the vessel's course over ground is currently facing, with accuracy of up to 0.1 degrees 
- Heading - The angle as a whole number of the vessel's current heading, i.e. the angle between north and the direction of the destination
- Bearing - The angle as a whole number of the vessel's current bearing, i.e. the angle between north and the direction the vessel is currently heading
- UTC Seconds - The UTC time when the data packet was generated


**Static Data**
- International Maritime Organisation Number (IMO)
- Call Sign - The international radio call sign assigned by the country of origin
- Name - The name of the vessel, up to a maximum of 20 characters
- Type - The AIS ID of the vessel. See [here
](https://help.marinetraffic.com/hc/en-us/articles/205579997-What-is-the-significance-of-the-AIS-Shiptype-number)- Dimensions - 
- Location of the positioning system's antenna on board the vessel 
- Type of positioning system
- Draught - The depth of the vessel below the waterline
- Destination - The name of the destination, up to a maximum of 20 characters
- Estimated Time of Arrival (ETA) - The ETA in UTC month/date hours:minutes

All information taken from: https://help.marinetraffic.com/hc/en-us/articles/205426887-What-kind-of-information-is-AIS-transmitted

The position reports and all other dynamic data are broadcasted frequently, estimated between 2-10 seconds based on the vehicle's velocity. However, the static data, like the name and dimensions, will only be broadcasted every 6 minutes.

All information found is as according to [AMSA](https://www.amsa.gov.au/page-categories/automatic-identification-system) and [MarineTraffic.com](https://help.marinetraffic.com/hc/en-us/articles/205426887-What-kind-of-information-is-AIS-transmitted).

