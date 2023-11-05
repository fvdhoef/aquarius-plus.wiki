# ESP Module

This module contains routines for sending commands to, reading from, and writing to the ESP32.

***

## esp_send_byte
<details><summary>Sends a byte to to the ESP2.</summary>

 |              |   |
 | ------------ | - |
 | **Input**    | **A**: _Byte to send_ | 

</details>

***

## esp_send_bytes

<details><summary>Send bytes from main memory to ESP32.</summary>

 |              |   |
 | ------------ | - |
 | **Input**    | **DE**: _Starting address_ | 
 |              | **BC**: _Number of bytes to write_ | 
 | **Output**   | **BC**: _Number of bytes written_ | 
 | **Clobbered** | **A**,**DE** |
 
</details>

***

## esp__send_strdesc
<details><summary>Send string pointed to by string descriptor.</summary>

 |              |   |
 | ------------ | - |
 | **Input**    | **HL**: _String descriptor address_ | 
 | **Clobbered** | **AF'**,**BC'**,**DE'**,**HL'** |
 
</details>

***

## esp_send_string
<details><summary>Send string to ESP32.</summary>

 |              |   |
 | ------------ | - |
 | **Input**    | **DE**: _String address_ | 
 |              | **BC**: _String length_ | 
 | **Output**   | **BC**: _Number of bytes written_ | 
 | **Clobbered* | **A**,**DE**,**HL** |

</details>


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
 | **Clobbered** | ****,****,**** |
 
</details>

-->
