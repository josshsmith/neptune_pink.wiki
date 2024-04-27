What sensors are used? What type of data is required? How are the sensors integrated?

# Sensor Integration - Overview
Sensor Integration is a vital part of all projects as it is produces the underlying data that all IoT systems require. Without appropriate, reliable sensor integration an IoT system will suffer severely. 

Fortunately for the project, the AIS is a dedicated and strict system that enables the reliable tracking of marine vehicles. Through the medium of very high frequency radio waves (161.975 MHz for AIS1, and 162.025 MHZ for AIS2), marine vehicles must consistently broadcast information about themselves to receivers. As such, only one sensor will be required to meet the requirements as outlined by Cobolt-4 and the KPIs - a radio receiver. The radio receiver will allow for tracking of nearby marine vehicles, often with a high data reliability from the dedicated broadcasting systems aboard. 

****

## Radio Receiver - RTL-SDR
The RTL-SDR radio receive is a Software Defined Radio (SDR) that allows for the abstracted reading of data from various radio frequencies. It can be connected to various devices via a USB-A connection and listen to data transmitted on multiple frequencies. For the AIS system, only frequencies 161.975 MHz and 162.025 MHz will be required. The radio receiver will receive the data transmitted through the AIS as a package, which can then be read by the device the receiver is attached to and interpreted as required. Therefore the sensor will be connected to a USB-A compatible device, either a Raspberry Pi or PC, and the data will be read and processed from this point.

TO BE ADVISED: The level of abstraction the RTL-SDR has access to is largely unknown. However, it appears not viable to undertaking the demodulating and reading process from scratch. Using and referencing either the [AIS-Catcher](https://github.com/jvde-github/AIS-catcher) or implementing a lower-level [gnuradio](https://www.gnuradio.org/) in python may be the best option, depending on what existing software we are allowed to use.

## AIS Data Protocol
The AIS data protocol will need to be investigated further once the team has access to the RTL-SDR. However, the information that is received from the RTL-SDR is known. The following information can be read:

For each frequency the information will be divided into 2250 time slots that are repeated every 60 seconds, according to the [AMSA](https://www.amsa.gov.au/page-categories/automatic-identification-system). The position reports and all other dynamic data are broadcasted frequently, estimated between 2-10 seconds based on the vehicle's velocity. However, the static data, like the name and dimensions, will only be broadcasted every 6 minutes as according to [AMSA](https://www.amsa.gov.au/page-categories/automatic-identification-system).

