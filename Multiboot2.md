부트로더 표준.

부트로더를 사용하는 하나의 통일된 방식을 제공하기 위해 정한 표준이다.

커널에서 multiboot2 표준을 준수하는 부트로더를 사용하려면, 그에 해당하는 규칙을 준수해야한다.

multiboot2의 구현체로 ***grub***가 있다.

___

#### Header structure

```
Offset | Type | Field Name   | Note
--     | --   |  --          | --
0      | u32  | magic        | required
4      | u32  | architecture | required
8      | u32  | header_length| required
12     | u32  | checksum     | required
16-XX  |      | tags         | required

```

> The Multiboot2 header must be contained completely within the first 32768 bytes of the OS image, and must be 64-bit aligned.

첫 32768 바이트 안에 존재해야하고, 64비트로 정렬되어 있어야함.

> The field ‘magic’ is the magic number identifying the header, which must be the hexadecimal value 0xE85250D6.

***magic number***를 통해 multiboot2 header가 어디있는지 찾음. magic number = 0xE85250D6.

***architecture***를 통해 어떤 프로세서를 사용하는 지 명시. 32bit i686이므로, 0을 사용. 

=> grub의 include/multiboot2.h에서 찾을 수 있다고 함. 왜 표준에 명시된 게 없을까?

***checksum*** = - (ARCH + MAGIC + LENGTH)

***tag*** General tag structure를 사용.

___

#### Reference

[specification](https://www.gnu.org/software/grub/manual/multiboot2/multiboot.html)

[OSDev](https://wiki.osdev.org/Multiboot)

[Writing an OS in Rust(first edition)](https://os.phil-opp.com/multiboot-kernel/)

[GRUB](https://www.gnu.org/software/grub/manual/grub/grub.html)