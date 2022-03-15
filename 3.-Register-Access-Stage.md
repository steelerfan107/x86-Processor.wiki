# Register Access Stage
Holds the register file, MMX file, and segment registers. 

## Pipeline Inputs
| Name | Size | Function |
| ---- | ---- | -------- |
| Ready | 1 bit | Shows if next stage is ready for our data? |
| MMX | 1 bit | Designates if operation uses MMX registers | 
| Reg A | 3 bits | Which register will be used for reg A. Used for selecting general purpose register or MMX register |
| Reg B | 3 bits | Which register will be used for reg B. Used for selecting general purpose register or MMX register |
| Immediate | 32 bits | Value of immediate. Passed to next stage |
| Displacement | 32 bits | Value of displacement |
| Segment Override | 6 bits | One hot selecting the segment register |
| SIB | 8 bits | SIB Byte |
| Opcode | 4 bits | |
| Opsize | 1 bit | Size of operand |
| ALU Control | 6 bits | Passed to next stage |
| Repeat | 1 bit | Designates if operation should be repeated |
| Size of Txn | 4 bits | |
| Valid | 1 bit | Shows if data in pipestage is valid |
| Branch Taken | 1 bit | |

## Pipeline Outputs
| Name | Size | Description |
| ---- | ---- | ----------- |
| Ready | 1 bit | ? |
| MMX | 1 bit | Designates if operation uses MMX registers |
| Reg A Value | 64 bits | Value of reg A. Could be general purpose or MMX depending on value of MMX bit |
| Reg B Value | 64 bits | Value of reg B. Could be general purpose or MMX depending on value of MMX bit |
| SIB Index | 32 bits | Index for SIB addressing |
| SIB | 8 bits | SIB byte |
| Displacement | 32 bits | Memory displacement |
| Memory Segment | 16 bits | Value of selected segment register |
| Stack pointer | 32 bits | stack pointer stuff idk tbh |
| Opcode | | |
| Opsize | | |
| Valid | 1 bit | Shows if pipestage data is valid |
| Branch Taken | 1 bit | |

## Writeback Inputs
| Name | Size | Description |
| ---- | ---- | ----------- |
| Register Input Select | 3 bits | Designates which register is an input |
| Register Input Size | 2 bits | Designates size of input |
| Register Input Data | 32 bits | Register data |
| Register Write Enable | 1 bit | Allows register to be written |
| MMX Input Select | 3 bits | Selects MMX register |
| MMX Input Data | 64 bits | MMX data |
| MMX Write Enable | 1 bit | Allows MMX to be written |
| Segment Register Select | 6 bits | One hot selection of Segment register |
| Segment Register Data | 16 bits | Data to be written |
| Segment Register Write Enable | 1 bit | Allows seg register to be written |

## Other outputs
| Name | Size | Description |
| ---- | ---- | ----------- |

## Components

### Register File
Holds registers

### MMX Register File
Holds mmx registers

### Segment Register File
Holds segment registers

### Stack logic
Does something idk

### Repeat logic
Modifies ECX and determines if repeat should continue

( i think it is more interesting to update ECX in this stage rather than stall and wait for writeback to update it )

## Stall Conditions

### General Purpose Register Dependency
Stall if a register read must wait for a register write

### MMX Register Dependency
Stall if MMX register read must wait for a register write

### Segment Register Dependency
Stall if segment register read must wait for a register write

### Write after write
1. ADD R1, ...
2. ADD R1, ...
3. ADD R2, R1

Should stall the execution of 2 until 1 is done



