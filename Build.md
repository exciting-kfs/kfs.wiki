# KFS - x86_32 Kernel project

## Environments
- Ubuntu 22.04
- Rustc: nightly-2023-06-30

## Getting Started
### Install Dependencies
- Docker
- Rust compiler
```
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

source $HOME/.cargo/env

rustup install nightly-2023-06-30

rustup component add rust-src --toolchain nightly-2023-06-30-x86_64-unknown-linux-gnu

rustup default nightly-2023-06-30-x86_64-unknown-linux-gnu
```

- Build and running dependencies
```
sudo apt install -y \
            gcc-i686-linux-gnu \
            qemu-system \
            qemu-utils \
            build-essential \
            xorriso \
            grub-pc \
            nasm 
```

---

### Kernel binary

- rust (nightly)
- nasm 
- GNU binutils
- make

---

### Run & Debug

- grub2
- xorriso
- qemu
- lldb

---

## Makefile Configs

- `RELEASE_MODE`

	- `y`: Enable all optimizations.
	- `n`: Debug mode. Generate debug symbols and enable run-time checkings.

- `DEBUG_WITH_VSCODE`

	- `y`: Debug with vscode. [CodeLLDB](https://marketplace.visualstudio.com/items?itemName=vadimcn.vscode-lldb) is needed.
	- `n`: Debug with plain LLDB.

---

## Makefile Targets

### Build

- `all` (default target), `rescue`: Create ISO rescue image.

- `build`: Create kernel binary.

- `doc`: Generate `libkernel.a` document.

- `clean`: Delete build artifacts.

- `re`: Perform clean-build

### Run

- `run`: Run kernel with Qemu.

- `debug`: Debug kernel with LLDB.

- `test`: Run tests.

### Utils

- `dump-header`: Dump kernel ELF headers.

- `dump-text`: Dump kernel .text sections.

- `size`: Show size of kernel binary.

- `doc-open`: Open `libkernel.a` document.
