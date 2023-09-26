# PAGED Module

This module contains routines for reading, writing to paged memory, copying between pages, and copying between main memory and paged memory.

***
## page_fast_copy

 |              |   |
 | ------------ | - |
 | **Input**    | **A**: _Destination Page_ | 
 |              | **A'**: _Source Page_ | 
 | **Output**   | **Zero Flag**: _Clear if both pages are valid, Set if not_ | 
 | **Clobbers** | **A**,**BC**,**DE**,**AF'**,**HL'**,**IX** |

**Action:** Copies an entire page to another page.

***
## page_fast_read_bytes

**Action:** Copies from paged memory to main memory with no page rollover.

***
## page_fast_write_bytes

**Action:** Copies from main memory to paged memory with no page rollover.

***
## page_fast_swap_bytes

**Action:** Swaps between main memory and paged memory with no page rollover.

***
## page_copy_bytes

**Action:** Copies from one memory page to another.

***
## page_fill_byte

**Action:** Fills range of paged memory with a byte.

***
## page_fill_word

**Action:** Fills range of paged memory with a word.

***
## page_map

**Action:** Maps page into bank. 

***
## page_restore

**Action:** Restores page that was in bank prior to _page_map_.

***
## page_swap_two

**Action:** Sets up temporary stack and maps pages into banks 1 and 2.

***
## page_restore_two

**Action:** Restores pages that were in banks 1 and 2 prior to _page_swap_two_.

***
## page_read_byte 

**Action:** Reads a byte from paged memory.

***
## page_write_byte

**Action:** Writes a byte to paged memory.

***
## page_read_word

**Action:** 

***
## page_write_word

**Action:** 

***
## page_restore_plus

**Action:** 

***
## page_restore_ram2

**Action:** 

***
## page_write_bytes

**Action:** 

***
## page_read_bytes

**Action:** 

***
## page_set4read_coerce

**Action:** 


***
## page_set4write_coerce

**Action:** 

***
## page_inc_addr

**Action:** 

***
## page_next_address

**Action:** 

***
## page_coerce_address

**Action:** 

***
## page_set_for_write

**Action:** 

***
## page_set_for_read

**Action:** 

***
## page_check_read_write

**Action:** 


***
## page_check_write

**Action:** 

***
## page_check_read

**Action:** 

***
## page_next

**Action:** 

***
## page_check_next

**Action:** 

***
## set_carry_flag

**Action:** 

***
## set_zero_flag

**Action:** 

