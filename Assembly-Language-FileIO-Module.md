# FileIO Module

This module contains high level file handling routines.

***

## file_load_binary
<details><summary>Load binary file into main memory.</summary>

 |               |   |
 | ------------- | - |
 | **Input**     | **BC**: _Maximum Length_
 |               | **DE**: _Start Address_
 |               | **HL**: _String descriptor address_
 | **Output**    | **A**:  _result code_
 |               | **BC**: _number of bytes actually read_
 |               | **DE**: _next destination address_
 | **Flags Set** | **S**   _if I/O error_
 | **Clobbered** | **HL**

</details> 

## file_load_paged
<details><summary>Load binary file into paged memory.</summary>

 |               |   |
 | ------------- | - |
 | **Input**     | **A**:  _page_
 |               | **BC**: _maximum length_
 |               | **DE**: _start address_
 |               | **HL**: _string descriptor address_
 | **Output**    | **A**:  _result code_
 |               | **BC**: _number of bytes actually read_
 |               | **DE**: _next destination address_
 |               | **H**:  _destination page_
 | **Flags Set** | **Z**   _if llegal page_
 |               | **C**   _if page overflow_
 |               | **S**   _if I/O error_
 | **Clobbered** | **AF'**, **H**

</details> 

<!--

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
