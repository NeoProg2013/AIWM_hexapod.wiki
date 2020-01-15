Hexapod using Modbus protocol for communication with external software. Also this protocol using for get service information and write data to configuration storage through extended Modbus commands: SERVICE_READ_MEMORY (0x64) and SERVICE_WRITE_MEMORY (0x65).

Full ModBus frame size should be less 256 bytes. If need more information about ModBus protocol, please see [ModBus specification](http://www.modbus.org/docs/Modbus_Application_Protocol_V1_1b.pdf)

***

### 1. Read holding registers (standart)
**Request**

| Address | Function code (0x03) | Start address | Registers count | CRC     |
|:---:    |:---:                 |:---:          |:---:            |:---:    |
| 1 byte  | 1 byte               | 2 bytes       | 2 byte          | 2 bytes |

**Response**

| Address | Function code (0x03) | Bytes count | Registers value     | CRC     |
|:---:    |:---:                 |:---:        |:---:                |:---:    |
| 1 byte  | 1 byte               | 2 bytes     | 2 * registers count | 2 bytes |

### 2. Write holding registers (standart)
**Request**

| Address | Function code (0x10) | Start address | Registers count | Bytes count | Registers value | CRC     |
|:---:    |:---:                 |:---:          |:---:            |:---:        | :---:           | :---:   |
| 1 byte  | 1 byte               | 2 bytes       | 2 bytes         | 1 byte      | N bytes         | 2 bytes |

**Response**

| Address | Function code (0x10) | Registers count | CRC     |
|:---:    |:---:                 |:---:            |:---:    |
| 1 byte  | 1 byte               | 2 bytes         | 2 bytes |

### 3. Read input registers (standart)
**Request**

| Device address | Function code (0x04) | Start address for read | Registers count for read | CRC |
|:---: |:---: |:---: |:---: |:---: |
| 1 byte | 1 byte | 2 bytes | 2 byte | 2 bytes |

**Response**

| Device address | Function code (0x04) | Bytes count | Data | CRC |
|:---: |:---: |:---: |:---: |:---: |
| 1 byte | 1 byte | 2 bytes | 2 * registers count | 2 bytes |

***

### 4. Service: read memory (custom)
**Request**

| Address | Function code (0x64) | Memory type | Start address | Bytes count | CRC     |
|:---:    |:---:                 |:---:        |:---:          |:---:        |:---:    |
| 1 byte  | 1 byte               | 1 bytes     | 4 bytes       | 1 byte      | 2 bytes |

Memory type:
- 0x00: internal RAM memory (not supported)
- 0x01: internal FLASH memory (not supported)
- 0x02: external EEPROM memory

**Response**

| Address | Function code (0x64) | Bytes count | Data   | CRC     |
|:---:    |:---:                 |:---:        |:---:   |:---:    |
| 1 byte  | 1 byte               | 1 bytes     | N byte | 2 bytes |

### 5. Service: write memory (custom)
**Request**

| Address | Function code (0x65) | Memory type | Start address | Bytes count | Data    | CRC     |
|:---:    |:---:                 |:---:        |:---:          |:---:        |:---:    |:---:    |
| 1 byte  | 1 byte               | 1 bytes     | 4 bytes       | 1 byte      | N bytes | 2 bytes |

Memory type:
- 0x00: internal RAM memory (not supported)
- 0x01: internal FLASH memory (not supported)
- 0x02: external EEPROM memory

**Response**

| Address | Function code (0x65) | Bytes count | CRC    |
|:---:    |:---:                 |:---:        |:---:   |
| 1 byte  | 1 byte               | 1 bytes     | N byte |