Welcome to the std-cmd wiki! This standard is designed for balloon command and control (vent, terminate, etc.) using LoRa or other methods.

Since the primary delivery method is LoRa features such as error correction, payload length, etc. don't need to be built in since LoRa already implements them.

# Format
#### Byte 0 - Header

- `0x42`

Identifiable byte that indicates that the following complies with the standard.

#### Byte 1 - Device ID

`FF` for all, other value for specific device

#### Byte 2 - Op Code

- 2 bits: RFU
- 6 bits: Op Code

Gives space for 64 commands with space for expansion to 256 or other features (maybe repetition?)

#### Byte 3 - 9

Some variable number of parameters (max 5 bytes) specific to the op code

# Commands
- `nop`: `0x00`
- `test`: `0x01`
- `text`: `0x02` - sends string to target device(s)
- `vent`: `0x03` - open/close/timed
- `reset`: `0x04`
- `pos`: `0x05` - position reporting control/request
- `term`: `0x06` - flight termination
- `ack`: `0x07` - command received, optionally includes response (includes op code)
- `nack`: `0x08` - command received but not recognized (includes op code)
- `err`: `0x09` - some error occurred
- `stat`: `0x0A` - returns diagnostics information
    -  ID, run time, clock speed, chip version, rom version, software version #
- `get` - get the value of a configuration parameter
- `set` - set the value of a configuration parameter