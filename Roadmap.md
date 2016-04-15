### Primary
- Make HTTP API fully compliant with cppp.io
- Split the HTTP API into its own module
- Set up each device to use a separate processor (using multiprocessing)
- Windows 10 IoT

### Intermediate
- Implement MQTT and websocket APIs: https://github.com/hybridgroup/cppp-io.js
- Create a web adapter that allows one device to control another using the HTTP API. This would allow multiple distributed devices to be connected across a wired or wireless network.
- Create an IR communication adapter
  - http://alexba.in/blog/2013/03/09/raspberrypi-ir-schematic-for-lirc/
  - This would be a new module (`zorg-ir` on PYPI).
  - A demo guide for setting up the hardware for this would be needed.

### Far Future
- 