# FRC RADIO (VH‐109)

## Ports
* RIO
* AUX 1
* AUX 2
* DS

## RIO Port:
* Input voltage: 4.5–19V
* Intended for NI roboRIO connection
* Speed: 10/100 Mbps

## AUX1 Port:
* PoE passthrough (switch on bottom)
* Suitable for Pi, RIO, camera, switch, etc.
* Speed: 10/100 Mbps

## AUX2 Port:
* PoE passthrough (switch on bottom)
* Suitable for Pi, RIO, camera, switch, etc.
* Speed: 10/100 Mbps

## DS Port (Driver Station):
	•	For switch, laptop, etc.
	•	Speed: 10/100/1000 Mbps



# Port Usage

After repetitive trial and error, talking with other teams, and completely ignoring the official documentation, this setup worked best:

* Use both AUX ports.
* Power the radio with DC 12V.
* Keep AUX PoE OFF.

We avoid PoE because:
	•	It heats the radio significantly.
	•	We don’t use PoE devices.

Our Setup
	•	12V DC input powers the radio.
	•	RoboRIO 2 → AUX 2 (Ethernet only).
	•	RIO power via PoE is inconsistent and overheats the radio, so we rely solely on the DC barrel jack.

Summary:
	•	USE 12V
	•	AUX 2 ← RIO


Back of the Radio
	•	AUX 1 → Raspberry Pi
	•	DS Port → PC (Driver Station)

The DS port can also be used for:
	•	Hardwired teleop connection
	•	Radio configuration

Connecting to Your PC

Use the DS port to connect the radio to your computer. This is required for configuration.


Radio Config & Management

The VH-109 comes with a failsafe/management subnet:
192.168.69.0/24

Try these addresses:
	•	http://192.168.69.0/
	•	http://192.168.69.1/
	•	http://10.0.1.1/
	•	http://10.76.03.1/
	•	http://10.76.03.4/

If your radio firmware is >1.1.0 (02/04/2024):
	•	mDNS is enabled
	•	You can also use: http://radio.local/

Radio Mode Example

Use Robot Radio Mode when you only have one radio.

When DIP switch #3 = ON and there is no valid 6 GHz AP, the radio will broadcast:
	•	2.4 GHz 802.11ax
	•	SSID: FRC-7603



“My radio doesn’t work anymore but it worked last time!” Fix

This reset method works reliably:
	1.	Turn off radio power.
	2.	Set Switch #3 (2.4/2.5 GHz mode) → OFF.
	3.	Power on the radio with mode OFF.
	4.	Wait until all LEDs become stable.
	5.	Switch #3 → ON.

This helps because the radio may be stuck expecting 5/6 GHz mode and trying to link to a base station radio.

Documentation
* WPILib Docs
* VH Quick Start Guide
* VH Programming Your Radio at Home
* VH Wiring Your Radio


Radio Mount Housing (2025 Season)

Onshape File:
https://cad.onshape.com/documents/1def8df335f32ce6183d33ff/w/ca76820e8058cb956912ce89/e/acf7540fc3cea0e02a8d2703

Note: Make the print slightly larger so the radio isn’t extremely tight.