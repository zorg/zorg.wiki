### Primary
- Make HTTP API fully compliant with cppp.io
- Split the HTTP API into its own module
- Set up each device to use a separate processor (using multiprocessing)

- New adapters
  - Windows 10 IoT
  - Raspberry Pi ([in progress](https://github.com/zorg/zorg-raspi))

### Intermediate

- Implement MQTT and websocket APIs: https://github.com/hybridgroup/cppp-io.js
- Create a web adapter that allows one device to control another using the HTTP API. This would allow multiple distributed devices to be connected across a wired or wireless network.
- Create an IR communication adapter
  - http://alexba.in/blog/2013/03/09/raspberrypi-ir-schematic-for-lirc/
  - This would be a new module (`zorg-ir` on PYPI).
  - A demo guide for setting up the hardware for this would be needed.
- Create a Bluetooth adapter
  - `zorg-bluetooth` module - standardized interface for communicating with Bluetooth devices
- Create an [Eddystone](https://developers.google.com/beacons/) driver
  - `zorg-eddystone` and `eddystone` modules

### Far Future

- 