# ESP Module

This module contains routines for sending commands to, reading from, and writing to the ESP32.

## esp_send_byte

<details><summary>Sends a byte to to the ESP2.</summary>

 |              |   |
 | ------------ | - |
 | **Input**    | **A**: _Byte to send_ | 

***Examples:***

```
ld      a,foo
call    esp_send_byte
```
> Send byte `foo` to ESP32

</details>

***
## esp_send_string

<details><summary>Send string to ESP32.</summary>

 |              |   |
 | ------------ | - |
 | **Input**    | **DE**: _String address_ | 
 |              | **BC**: _String length_ | 
 | **Output**   | **BC**: _Number of bytes written_ | 
 | **Clobbers** | **A**,**DE**,**HL** |
 

***Examples:***

```
ld de,string
ld bc,strend-string
call esp_send_string

string: byte "This is a string"
strend:
```
> Sends string `This is a string` to the ESP32.
 

<!--
***
## routine_name

<details><summary>.</summary>

 |              |   |
 | ------------ | - |
 | **Input**    | ****: __ | 
 |              | ****: __ | 
 | **Output**   | ****: __ | 
 |              | ****: __ | 
 | **Clobbers** | ****,****,**** |
 

***Examples:***

```

```

> 

</details>

-->
