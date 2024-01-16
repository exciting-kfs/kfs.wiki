## KFS v0.0.1

This video shows our kernel can handle keyboard inputs and monitor outputs.
To implement this, We have to make drivers for PS2 controller and VGA text area.

https://github.com/exciting-kfs/kfs/assets/56795942/5123f8ce-1091-4257-80af-bc01f0a4ada7

## KFS v0.0.2

This video shows our kernel running with simple shell and crash report feature implemented by stack trace.

https://github.com/exciting-kfs/kfs/assets/56795942/6ebe9728-cdc4-4d64-8976-977cc4859b12

## KFS v0.0.5

In this version, We made a process management system with a simple round robin scheduler.
Now, our kernel has an init process and can make a child process with `fork` syscall.
Also, it can run a program written in `C`. To enable this, although there is no filesystem where programs is stored, `C` codes is compiled to raw binary and it is embedded into the kernel.

This video shows the execution of programs written in `C` which test kernel's signal systems.

https://github.com/exciting-kfs/kfs/assets/56795942/40c21b2d-c4a6-4509-9c98-97e3630d78cf

