Using: [CAN Bit Time Calculator: can-wiki.info](http://www.bittiming.can-wiki.info/)

## CAN Bit Rate Values  

| Rate (Bits/s) | Prescaler | SEG1 | SEG2 | Sample Point | Register   |
|---------------|-----------|------|------|--------------|------------|
| 1000000       |  3        | 11   | 2    | 85.7         | 0x001a0002 |
| 500000        |  6        | 11   | 2    | 85.7         | 0x001a0005 |
| 250000        |  12       | 11   | 2    | 85.7         | 0x001a000b | 
| 125000        |  21       | 13   | 2    | 87.5         | 0x001c0014 |
| 100000        |  28       | 12   | 2    | 86.7         | 0x001b001b |
| 50000         |  56       | 12   | 2    | 86.7         | 0x001b0037 |
MASK = 007F03ff

## CAN_BTR Register 

| Segment                      | Mask         |
|------------------------------|--------------|
| Prescaler                    | 0x000003ff   |
| Time Segment 1               | 0x000F0000   |
| Time Segment 2               | 0x00700000   |
| Resynchronization Jump Width | 0x03000000   |
| Loop Back Mode               | 0x40000000   |
| Silent Mode                  | 0x80000000   |

## CUBE MX View 

![image](https://github.com/user-attachments/assets/875db8bc-2f6c-42d2-a3b3-26810aea1011)

## Code View 

![image](https://github.com/user-attachments/assets/e5613da2-8a4b-4376-bbd4-683a86a09c17)

## Reference Setup 


![image](https://github.com/user-attachments/assets/e5e71521-afeb-47a3-ba9d-26fb159c8479)


![image](https://github.com/user-attachments/assets/f16bb4e0-5d69-4894-a90f-c9efd17844e3)

