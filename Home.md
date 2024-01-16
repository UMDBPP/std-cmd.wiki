Welcome to the std-cmd wiki! This standard is designed for balloon command and control (vent, terminate, etc.) using LoRa or other methods.

# Format
#### Byte 0

- Special header

#### Byte 1

- Device ID
- `FF` for all, other value for specific device

#### Byte 2

- 2 bits: RFU
- 6 bits: Op Code


> Rest of the bytes are params specific to the command

