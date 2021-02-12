Communication currently uses the Nordic UART Service (NUS) for simplicity. This uses the service UUID `6E400001-B5A3-F393-E0A9-E50E24DCCA9E (16-bit offset: 0x0001)` with two characteristics:
* RX (to send data to Rover) `6E400002-B5A3-F393-E0A9-E50E24DCCA9E`
* TX (to send data to App) '6E400003-B5A3-F393-E0A9-E50E24DCCA9E'

It may be beneficial to expose sensors as their own service/characteristics.

## Rover
Currently using Adafruit's bluefruit library. Will likely have to move to the ArduinoBLE library when building out the software for the Arduino Nano 33 BLE because Nordic SoftDevice features are not available, including the NUS.

## RoverDriver Web
Most Bluetooth related functions are in Rover.js (or at least that is the intention). When searching, the browser filters for devices with the 'rover-' name prefix that implement the NUS service UUID.
