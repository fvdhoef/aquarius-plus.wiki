# PAGED Module

This module contains routines for reading, writing to paged memory, copying between pages, and copying between main memory and paged memory.


_**Note:** The following documentation is incorrect._

***
## page_check_read_write

<details><summary>Verifies that source and destination pages are valid for read and write..</summary>

 |              |   |
 | ------------ | - |
 | **Input**    | **IYL**: _Destination Page_ | 
 |              | **IYH**: _Source Page_ | 
 | **Output**   | **Zero Flag**: _Clear if both pages are valid, Set if not_ | 
 | **Clobbers** | **A** |
 |              | ** **: _ _ | 

</details>

***
## page_copy_bytes

<details><summary>Copies from one memory page to another.</summary>

 |              |   |
 | ------------ | - |
 | **Input**    | **BC**: _Byte Count_ | 
 |              | **DE**: _Destination Address _ | 
 |              | **HL**: _Source Address_ | 
 |              | **IYL**: _Destination Page_ | 
 |              | **IYH**: _Source Page_ | 
 | **Output**   | **Zero Flag**: _Set if either page is invalid_ | 
 |              | **Carry Flag**: _Set if overflow_ |
 | **Clobbers** | **A**,**BC**,**DE**,**HL**,**AF'**,**HL'**,**IX** |


</details>

***
## page_fast_copy

<details><summary>Copies an entire page to another page with no rollover.</summary>

 |              |   |
 | ------------ | - |
 | **Input**    | **BC**: _Byte Count_ | 
 |              | **DE**: _Destination Address _ | 
 |              | **HL**: _Source Address_ | 
 |              | **IYL**: _Destination Page_ | 
 |              | **IYH**: _Source Page_ | 
 | **Output**   | **Zero Flag**: _Clear if both pages are valid, Set if not_ | 
 | **Clobbers** | **A**,**BC**,**DE**,**HL**,**BC'**,**HL'** |

</details>

***
## page_full_copy

<details><summary>Copies an entire page to another page.</summary>

 |              |   |
 | ------------ | - |
 | **Input**    | **IYL**: _Destination Page_ | 
 |              | **IYH**: _Source Page_ | 
 | **Output**   | **Zero Flag**: _Clear if both pages are valid, Set if not_ | 
 | **Clobbers** | **A**,**BC**,**DE**,**HL**,**BC'**,**HL'** |

</details>

***
## page_fast_read_bytes

<details><summary>Copies from paged memory to main memory with no page rollover.</summary>

</details>

***
## page_fast_write_bytes

<details><summary>Copies from main memory to paged memory with no page rollover.</summary>

</details>

***
## page_mem_swap_bytes

<details><summary>Swaps between main memory and paged memory with no page rollover.</summary>

</details>

***
## page_fill_byte

<details><summary>Fills range of paged memory with a byte.</summary>

</details>

***
## page_fill_word

<details><summary>Fills range of paged memory with a word.</summary>

</details>

***
## page_map

<details><summary>Maps page into bank.</summary>

</details> 

***
## page_restore

<details><summary>Restores page that was in bank prior to _page_map_.</summary>

</details>

***
## page_restore_two

<details><summary>Restore pages that were in banks 1 and 2 prior to  page_swap_two call.</summary>

 |              |   |
 | ------------ | - |
 | **Reads**    | **BANK2PAGE**, **BANK3PAGE**, **PLUSTCK** |
 | **Clobbers** | **AF'**,**IX**             |

</details>

***
## page_read_byte 

<details><summary>Reads a byte from paged memory.</summary>

</details>

***
## page_swap_two

<details><summary>Disable interrupts, set up temporary stack, and swap pages into Banks 2 and 3.</summary>

 |              |   |
 | ------------ | - |
 | **Input**    | **A**: _Page to Swap into Bank 3_         | 
 |              | **A'**: _Page to Swap into Bank 2_        | 
 | **Writes**   | **BANK2PAGE**, **BANK3PAGE**, **PLUSTCK** |
 | **Clobbers** | **AF**,**AF'**,**HL'**,**IX**             |

Call **page_restore_two** to restore original pages.

</details>

***
## page_write_byte

<details><summary>Writes a byte to paged memory.</summary>

</details>

***
## page_read_word


***
## page_write_word


***
## page_restore_plus


***
## page_restore_ram2


***
## page_write_bytes


***
## page_read_bytes


***
## page_set4read_coerce

***
## page_set4write_coerce


***
## page_inc_addr


***
## page_next_address


***
## page_coerce_address


***
## page_set_for_write


***
## page_set_for_read

***
## page_check_write

***
## page_check_read

***
## page_next

***
## page_check_next

***
## set_carry_flag

***
## set_zero_flag

