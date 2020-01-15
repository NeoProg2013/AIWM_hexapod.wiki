Hexapod use Modbus-like protocol with custom commands for communication with external software. This protocol using for get service information and write data to configuration storage through extended Modbus commands: READ_MEMORY (0x64) and WRITE_MEMORY (0x65).

Standart ModBus commands is not supported. Hexapod using only ModBus frame format, CRC16 calculation algorithm and exception codes.

***

### 1. Read memory command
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

### 2. Write memory command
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