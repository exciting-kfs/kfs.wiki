Global Descriptor Table.

cpu가 메모리와 시스템에 대해 어떻게 관리, 작동하라고 명령하는 테이블.
___

#### entry type

```
GDT + - Segment Descriptor (S==1) + - Code Segment (type=0b1xxx)
    |                             + - Data Segment (type=0b0xxx)
    |                             
    + - System Descriptor  (S==0) + - LDT (Local Descriptor Table)
                                  + - Task Gate
                                  + - TSS (Task State Segment)
                                  + - Call Gate
                                  + - Interrupt Gate
                                  + - Trap Gate
```
___

#### how to set table to use?

GDTR
```
48(79)                         16 15                  0
+ ------------------------------ + ------------------ +
| 32(64)-bit Linear Base Address | 16-Bit Table Limit |
+ ------------------------------ + ------------------ +
```

assembly
```
gdtr:
  dw GDT_LEN - 1
  db GDT_ADDR

code:
  lgdt [gdtr]
```
___


#### Reference

[Intel® 64 and IA-32 Architectures Software Developer’s Manual Volume 3(Four Volume Set)](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html)