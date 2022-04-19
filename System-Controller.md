# Description

The System Controller contains seperate parallel state machines handling jumps, interrupts, and HALT instructions.

## Instruction Memory Interface
| Name | Size | Function |
| ---- | ---- | -------- |
| mem_valid | 1 bit | Indicates valid transaction |
| mem_ready | 1 bit | Indicates transaction was accepted |
| mem_address | IADDRW bits | The address of the transaction |
| mem_wr_en | 1 bit | Transaction is a write |
| mem_wr_data  | IDATAW bits | The write data of the transaction. |
| mem_wr_size | ISIZEW bits | The size of the transaction |
| mem_dp_valid | 1 bit | Indicates valid data response |
| mem_dp_ready  | 1 bit | Indicates valid data was accepted |
| mem_dp_read_data | IDATAW bits | The return data bus. |

## System Controller Control Interface
| Name | Size | Description |
| ---- | ---- | ----------- |
| flush_fetch | 1 bit | Output |
| flush_decode_0 | 1 bit | Output |
| flush_decode_1 | 1 bit | Output |
| flush_register | 1 bit | Output |
| flush_address | 1 bit | Output |
| flush_execute | 1 bit | Output |
| flush_writeback | 1 bit | Output |
| fetch_load | 1 bit | Output |
| fetch_load_address | 32 bits | Output |
| decode_start_interrupt | 1 bit | Output |
| decode_end_interrupt | 1 bit | Input |
| reg_load_cs | 1 bit | Output |
| reg_cs | 1 bit | Output |

## System Control Missed Jump

## Components

### Interrupts

#### Top Level Diagram

![image](https://user-images.githubusercontent.com/2293503/163900500-7b5f274e-0e2d-46b6-8843-bd4ff7f6322c.png)

#### State Diagram

![image](https://user-images.githubusercontent.com/2293503/163900448-2cb82547-af35-4b8d-89eb-631761333d63.png)





