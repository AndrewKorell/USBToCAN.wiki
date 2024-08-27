



## Receiving Data 

1. Send SDO Read Request 
2. Check HAL Status for transmission - if failed return response  
3. Wait for response in RX interrupt - if timeout return response 
4. Return Response 

## Writing Data 

We don't know the length of the data byte and some systems may reject the wrong length. So we'll let the system give us the length by reading first 

1. Send SDO Read Request
2. Check HAL Status for transmission - if failed return response 
3. Wait for response from RX interrupt  - if timeout return response 
4. Send SDO Write Request
5. Check HAL Status for transmission - if failed return response
6. Wait for response in Rx interrupt - if timeout return response 
7. Return Response 

## Payload 

| B7   | B6    | B5    | B4    | B3    | B2    | B1    | B0    |
|------|-------|-------|-------|-------|-------|-------|-------|
| CMD  | Index | Index | Sub   | Data  | Data  | Data  | Data  |
|      |  Lo   |  Hi   | Index | Byte0 | Byte1 | Byte2 | Byte3 | 

## Out going header

CAN_TxHeaderTypeDef 
-------------------
* DLC = 8
* ExtId = 0 // not in use 
* IDE = CAN_ID_STD
* RTR = CAN_RTR_DATA
* StdId = 0x600 + node_id 
* FunctionalState = DISABLE

## In coming header 

CAN_TxHeaderTypeDef 
-------------------
* DLC -> number of bytes
* ExtId -> don't read  
* IDE = -> expecting CAN_ID_STD
* RTR = -> ignore should always be 0
* StdId -> expecting 0x580 + node_id 
* FunctionalState = DISABLE
* TimeStamp - 0x0000 - 0xffff if Time Triggered Communications Mode Enabled. 

# References 

https://docs.octave.dev/docs/canopen-reference-guide
https://cache.industry.siemens.com/dl/files/771/109479771/att_993267/v1/109479771_CANopen_Tutorial_V20_en.pdf
