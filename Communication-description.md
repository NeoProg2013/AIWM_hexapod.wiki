Hexapod using Modbus-like protocol with custom commands for communication with external software. This protocol using for get service information and write data to configuration storage through extended Modbus commands: SERVICE_READ_MEMORY (0x64) and SERVICE_WRITE_MEMORY (0x65).

***

### 1. Service: read memory
**Request**

| Address | Function code (0x64) | Memory section | Start address | Bytes count | CRC     |
|:---:    |:---:                 |:---:           |:---:          |:---:        |:---:    |
| 1 byte  | 1 byte               | 1 bytes        | 4 bytes       | 1 byte      | 2 bytes |

Memory type:
- 0x00: internal RAM memory
- 0x01: external EEPROM memory

**Response**

| Address | Function code (0x64) | Bytes count | Data   | CRC     |
|:---:    |:---:                 |:---:        |:---:   |:---:    |
| 1 byte  | 1 byte               | 1 bytes     | N byte | 2 bytes |

### 2. Service: write memory
**Request**

| Address | Function code (0x65) | Memory section | Start address | Bytes count | Data    | CRC     |
|:---:    |:---:                 |:---:           |:---:          |:---:        |:---:    |:---:    |
| 1 byte  | 1 byte               | 1 bytes        | 4 bytes       | 1 byte      | N bytes | 2 bytes |

Memory type:
- 0x00: internal RAM memory
- 0x01: external EEPROM memory

**Response**

| Address | Function code (0x65) | Bytes count | CRC    |
|:---:    |:---:                 |:---:        |:---:   |
| 1 byte  | 1 byte               | 1 bytes     | N byte |