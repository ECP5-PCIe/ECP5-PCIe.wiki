# Installation

## Prerequisites

- [nextpnr](https://github.com/YosysHQ/nextpnr/)
- [yosys](https://github.com/YosysHQ/yosys)
- [Project Trellis](https://github.com/YosysHQ/prjtrellis)
- [OpenOCD](https://openocd.org/)
- [Python 3.7+](https://www.python.org/)
- [Amaranth](https://github.com/amaranth-lang/amaranth)
- [setuptools](https://pypi.org/project/setuptools/)

## Install

### Arch Linux

This assumes that you have [yay](https://aur.archlinux.org/packages/yay/) installed.

```sh
pacman -S python
yay -S nextpnr-git yosys-git trellis-git openocd-git
pip install setuptools git+https://github.com/amaranth-lang/amaranth.git#egg=amaranth
python Gateware/setup.py develop
```

### ECP5-PCIe

Execute `python setup.py develop` in the Gateware folder if you didn't before.

Have fun!

[Setup](Setup)