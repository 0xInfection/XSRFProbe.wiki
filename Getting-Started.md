### Python Versions
Originally built on Python 2, XSRFProbe later was migrated to Python 3 due to some missing features in Python 2.x versions which did not allow optimised performance and even caused some dependency issues.

XSRFProbe is now fully compatible with __Python 3.x__ (preferably > 3.4) versions at present.

### Operating Systems
XSRFProbe has been tested on Linux (Arch, Debian, Ubnutu), Termux, Mac, and works as expected. Feel free to [report](https://github.com/0xInfection/XSRFProbe/issues/new) any bugs you might encounter.

### Colors
Mac & Windows doesn't support ANSI escape sequences so the output won't be colored on Mac & Windows. However you can still use XSRFProbe on them.

### Dependencies
XSRFProbe needs some libraries to run efficiently. Apart from in-built libraries, some require installation via `pip`. You can do a `pip3 install -r requirements.txt` to get it done. Following are the dependencies: 
- requests
- lxml
- bs4
- stringdist

Rest of the Python libraries used by XSRFProbe are standard libraries which come pre-installed with a Python 3.x interpreter.