All messages are transmitted over the RX or TX characteristic.

# Message Format

Please note that some messages may only have a HEADER and no content. This is the case for simple commands (ex. STOP).

## To RoverDriver Web from Rover

`1 byte - HEADER`: Determines the "subject" of the message

`n byte - CONTENT`: This can be an arbitrary length. Keep short (~<12 characters) to prevent collisions

A short delay may be needed after transmitting to ensure the receiving device has time to read/parse the message.


## To Rover from RoverDriver Web
`1 byte - '!'`: Informs the device that the following bytes are a message

`1 byte - HEADER`: Determines the "subject" of the message

`n byte - CONTENT`: This can be an arbitrary length. Keep short (~<12 characters) to prevent collisions

`1 byte - CHECKSUM`: Calculated using the following snippet:

```  
for (uint8_t i=0; i<replyidx-1; i++) {
  xsum += packetbuffer[i];
}
xsum = ~xsum;
```

Where `~` is the NOT operation (aka. unary complement/bit inversion).

# Defined Headers
| HEADER | Name | Direction | CONTENT |
| --- | --- | :---: | --- |
| `0xA1 `| Operating mode | to controller | `0x00`: idle |
|||| `0x01`: under control |
|||| `0x02`: motors under control |
| `0xA2 `| Voltage | to controller | in volts |
| `0xA3 `| On Time | to controller | Time since last reset in sec. |
|||||
| `0xB1 `| Accelerometer | to controller | `XYZ`, where X, Y and Z are 4 byte floats, in m/s^2 |
| `0xB2 `| Gyroscope | to controller | `XYZ`, where X, Y and Z are 4 byte floats, in deg/s |
| `0xB3 `| Magnetometer | to controller | `XYZ`, where X, Y and Z are 4 byte floats, in G (gauss) |
|||||
| `0xC0 `| STOP | to rover | Stop all motors. Enter 0x01 (under control) mode |
| `0xC1 `| Enable motor control | to rover | Enter 0x02 (motors under control) mode |
| `0xC2 `| Enable motor control | to rover | Enter 0x02 (motors under control) mode |
| `0xCA `| Key input | to rover | See [key input content below](https://github.com/angelolu/RoverDriver/wiki/Communication-Format#key-input-content) |
| `0xCE `| Set speed target | to rover | Set targeted speed (`"1"` - `"10"`) |
|| Speed target | to controller | Current target speed.  Should reset to 1 when motors are stopped.|
|||||
| `0xD0 `| - | - | - |
| `0xD1 `| Controller 1 (Front Right)| to controller | See [controller status content below](https://github.com/angelolu/RoverDriver/wiki/Communication-Format#motor-controller-status-content) |
||| to rover | any one byte, clears latched errors |
| `0xD2 `| Controller 2 (Front Left)| to controller | See [controller status content below](https://github.com/angelolu/RoverDriver/wiki/Communication-Format#motor-controller-status-content) |
||| to rover | any one byte, clears latched errors |
| `0xD3 `| Controller 3 (Rear Right)| to controller | See [controller status content below](https://github.com/angelolu/RoverDriver/wiki/Communication-Format#motor-controller-status-content) |
||| to rover | any one byte, clears latched errors |
| `0xD4 `| Controller 4 (Rear Left)| to controller | See [controller status content below](https://github.com/angelolu/RoverDriver/wiki/Communication-Format#motor-controller-status-content) |
||| to rover | any one byte, clears latched errors |
# Key Input Content
Format: `[KEY][STATE]`
| Name| Message |
| --- | --- |
| [KEY] | one byte key identifier|
|| `"1"` increase speed |
|| `"2"` decrease speed |
|| `"5"` forward |
|| `"6"` reverse |
|| `"7"` left |
|| `"8"` right |
| [STATE] | one byte key state |
|| `"1"` key down |
|| `"0"` key up |

# Motor Controller Status Content
Format: `[STATUS][ERROR_HALTING][VIN_VOLTAGE][CURRENT][FEEDBACK][LAST_RESET]`

| Name| Message |
| --- | --- |
| [STATUS] | int8_t `1`: OK (should always be OK when on)|
| | `-1`: ERROR|
| [ERROR_HALTING] | two byte, [error description](https://www.pololu.com/docs/0J73/7.7) |
| [VIN_VOLTAGE] | two byte, measurement of the voltage supplied to the Jrk’s VIN pin, in millivolts |
| [CURRENT] | two byte, measurement of the current running through the motor, in milliamps |
| [TARGET] | two byte, duty cycle Jrk has been commanded to maintain |
| [DUTY_CYCLE] | two byte, duty cycle Jrk is sending |
| [FEEDBACK] | two byte, scaled feedback |
| [LAST_RESET] | one byte,  cause of the Jrk’s last full microcontroller reset |
||0: Power up|
||1: Brown-out reset|
||2: Reset line (RST) pulled low by external source|
||4: Watchdog timer reset (should never happen)|
||8: Software reset (by firmware upgrade process)|
||16: Stack overflow (should never happen)|
||32: Stack underflow (should never happen)|