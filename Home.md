Welcome to the std-cmd wiki! This standard is designed for balloon command and control (vent, terminate, etc.) using LoRa or other methods.

Since the primary delivery method is LoRa features such as error correction, payload length, etc. don't need to be built in since LoRa already implements them.

# Format
#### Byte 0 - Header

Not sure what to make this, just needs to be an identifiable byte that indicates that the following complies with the standard.

#### Byte 1 - Device ID

`FF` for all, other value for specific device

#### Byte 2 - Op Code

- 2 bits: RFU
- 6 bits: Op Code

Gives space for 64 commands with space for expansion to 256 or other features (maybe repetition?)

#### Byte 3 - n

Some variable number of parameters specific to the op code

# Commands
- `nop`
- `test`
- `text` - sends string to target device(s)
- `vent` - open/close/timed
- `reset`
- `pos` - position reporting control/request
- `term` - flight termination
- `ack` - command received (includes op code)
- `nack` - command received but not recognized (includes op code)
- `err` - some error occurred