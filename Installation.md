# Installation

## Requirements

- Linux
- GCC
- ncurses (`libncurses-dev`)

## Install ncurses

```bash
# Ubuntu / Debian
sudo apt install libncurses-dev

# Arch
sudo pacman -S ncurses

# Fedora
sudo dnf install ncurses-devel
```

## Build from source

```bash
git clone https://github.com/ginluv21/typecode.git
cd typecode
make
./typecode
```

## Makefile targets

```bash
make          # Build the project
make run      # Build and run
make debug    # Build with -g -fsanitize=address,undefined
make clean    # Remove build artifacts
```
