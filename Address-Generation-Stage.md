# Address Generation Stage
Handles address generation for memory access

## Pipeline Inputs
| Name | Size | Description |
| ---- | ---- | ----------- |
| Ready | 1 bit | |
| MMX | 1 bit | Designates if operation uses MMX registers |
| Reg A Data | 32 bits | Holds output of register A |
| Reg B Data | 32 bits | Holds output of register B |
| SIB Index | 32 bit | Holds value of SIB index register data |
| SIB | 32 bit | SIB Byte |
| Displacement | 32 bits | Memory displacement |
| Memory Segment | 16 bits | Value of selected segment register |
| Stack pointer | 32 bits | |
| Opcode | |
| Opsize | |
| Valid | 1 bit | |
| Branch Taken | 1 bit | |

## Pipeline Outputs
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

### Descriptor Decoding
Combine with MMX bit to determine if the registers are using general operations or MMX operations
| Value | Result |
| ----- | ------ |
| 0 | Contains a value from a general purpose register or a displacement. No memory access needed |
| 1 | Contains address from a general purpose register. Needs memory access |

## Components

### Address generation block
Creates an address for memory access

## Exceptions

### Segment Limit Exception
Causes exception if there is a memory read attempt across segment limits