# FileIO Module

This module contains high level file handling routines.

***

## file_load_paged
<details><summary>Load binary file into paged memory.</summary>

 |               |   |
 | ------------- | - |
 | **Input**     | **A**:  _Page_
 |               | **BC**: _Maximum Length_
 |               | **DE**: _Start Address_
 |               | **HL**: _String descriptor address_
 | **Output**    | **A**:  _result code_
 |               | **BC**: _number of bytes actually read
 |               | **DE**: _next destination address 
 |               | **H**:  _destination page
 | **Flags Set** | **Z**   _if llegal page
 |               | **C**   _if page overflow
 |               | **S**   _if I/O error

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
