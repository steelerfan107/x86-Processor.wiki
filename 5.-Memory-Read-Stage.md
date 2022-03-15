# Memory Read Stage
Reads from memory based on addresses generated in previous stage. 

## Pipeline Inputs
| Name | Size | Description |
| ---- | ---- | ----------- |
| Ready | | |
| MMX | 1 bit | Designates if operation uses MMX register |
| Address A/Value A | 64 bit | Holds either an address if there is a memory read required, or the value from a register |
| Address B/Value B | 64 bit | Holds either an address if there is a memory read required, or the value from a register |
| Descriptor for A | 1 bit | Shows what is in Address A/Value A |
| Descriptor for B | 1 bit | Shows what is in Address A/Value B |
| Stack pointer | 32 bit | |
| Opcode | | |
| Opsize | | |
| Valid | 1 bit | |
| Branch taken | 1 bit | |

## Pipeline Outputs
| Name | Size | Description |
| ---- | ---- | ----------- |
| Ready | |
| MMX | 1 bit | Shows if its an MMX operation |
| Operand A | 64 bit | Value A for ALU operation. Will be in lower 32 bits if its 32 bit, or take up full 64 bit if its MMX |
| Operand B | 64 bit | Value B for ALU operation. Will be in lower 32 bits if its 32 bit, or take up full 64 bit if its MMX |
| Stack Pointer | 32 bit | |
| Opcode | | |
| Opsize | | |
| Valid | 1 bit | |
| Branch taken | 1 bit | |

## Components 

### Memory Access Unit
Communicates with the memory over the bus to populate either one or both Operand registers if needed