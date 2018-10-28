### Compatibility
#### Python Versions
Originally built on Python 2, XSRFProbe later was migrated to Python 3 due to some missing features in Python 2.x versions which did not allow optimised performance and even caused some dependency issues.

XSRFProbe is now fully compatible with __Python 3.x__ versions at present.

#### Operating Systems
XSRFProbe has been tested on Linux (Arch, Debian, Ubnutu), Termux, Mac, and works as expected. Feel free to [report](https://github.com/0xInfection/XSRFProbe/issues/new) any bugs you might encounter.

#### Colors
Mac & Windows don't support ANSI escape sequences so the output won't be colored on Mac & Windows.

### Dependencies
- tld
- requests
- lxml
- bs4

Rest of the Python libraries used by Photon are standard libraries which come preinstalled with a Python 3.x interpreter.