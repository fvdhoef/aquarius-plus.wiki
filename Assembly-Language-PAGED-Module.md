# PAGED Module

This module contains routines for reading, writing to paged memory, copying between pages, and copying between main memory and paged memory.

***
## page_copy

 |              |   |
 | ------------ | - |
 | **Input**    | **A**: _Destination Page_ | 
 |              | **A'**: _Source Page_ | 
 | **Output**   | **Zero Flag**: _Clear if both pages are valid, Set if not_ | 
 | **Clobbers** | **A**,**BC**,**DE**,**AF'**,**HL'**,**IX** |

**Action:** Copies an entire page to another page.

***
## page_copy_bytes_from

**Action:** Copies from paged memory to main memory with no page rollover.

***
## 

**Action:** 

***
## 

**Action:** 

***
## 

**Action:** 

***
## 

**Action:** 

***
## 

**Action:** 

***
## 

**Action:** 

***
## 

**Action:** 

***
## 

**Action:** 



