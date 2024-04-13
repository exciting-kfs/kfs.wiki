## KFS v0.0.1

This video shows our kernel's capability to manage keyboard inputs and monitor outputs.
To achieve this, We have to develop drivers for PS2 controller and VGA text area.

https://github.com/exciting-kfs/kfs/assets/56795942/5123f8ce-1091-4257-80af-bc01f0a4ada7

## KFS v0.0.2

This video shows our kernel operating with a simple shell and a crash report feature implemented through stack trace.

https://github.com/exciting-kfs/kfs/assets/56795942/6ebe9728-cdc4-4d64-8976-977cc4859b12

## KFS v0.0.5

In this version, We have implemented a process management system with a simple round robin scheduler.
Our kernel now includes an init process and can create child processes using `fork` syscall. Despite the absence of filesystem to store programs, the kernel can execute `C` programs. To achieve this, `C` codes is compiled to raw binary and then embedded into the kernel.

This code is the init process source code for user-level testing.
```
int main(void) {

	for (const char **p = tests; *p; p++) {
		int pid = fork();
		if (pid == 0) {
			ft_putstr("\x1b[32mRUN: ");
			ft_putstr(*p);
			ft_putstr("\x1b[39m\n");
			exec(*p);
			_exit(128);
		}
		waitpid_verbose(pid, *p);
	}

	ft_putstr("====TEST FINISHED.====\n");

	for (;;) {
		waitpid_verbose(-1, "");
	}

	return 0;
}
```

This video shows the execution of C programs that test kernel's signal systems.

https://github.com/exciting-kfs/kfs/assets/56795942/40c21b2d-c4a6-4509-9c98-97e3630d78cf

## KFS v0.1.0

https://www.youtube.com/watch?v=MkH1cvJ4n3Q

