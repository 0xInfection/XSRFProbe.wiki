## Compatibility
### Python Versions
Originally built on Python 2, XSRFProbe later was migrated to Python 3 due to some missing features in Python 2.x versions which did not allow optimised performance and even caused some dependency issues.

XSRFProbe is now totally compatible with __Python 3.x__ (preferably > 3.4) versions at present.

### Operating Systems
XSRFProbe has been tested on Linux (Arch, Debian, Ubuntu), Windows and Mac, and works as expected. Feel free to [report](https://github.com/0xInfection/XSRFProbe/issues/) any bugs you might encounter.

### Colors
Mac & Windows doesn't support ANSI escape sequences so the output won't be colored on Mac & Windows. However you can still use XSRFProbe on them.

### Dependencies
XSRFProbe needs some libraries to run efficiently. Apart from in-built libraries, some require installation via `pip`.

Following are the dependencies that XSRFProbe engine requires: 
- [requests](https://pypi.org/project/requests/)
- [lxml](https://pypi.org/project/lxml/)
- [bs4](https://pypi.org/project/bs4/)
- [stringdist](https://pypi.org/project/stringdist/)
- [tld](https://pypi.org/project/tld/)

Rest of the Python libraries used by XSRFProbe are standard libraries which come pre-installed with a Python 3.x interpreter.

## Installation
➲ Clone the repo locally and navigate to the directory.
```
git clone https://github.com/0xinfection/XSRFProbe.git
cd XSRFProbe/
```
➲ Install the dependencies.
```
pip3 install -r requirements.txt
```
➲ Launch the script.
```
python3 xsrfprobe.py
```
You'll see the list of arguments XSRFProbe takes in. Let the scanner load up. It confirms that the site is up and thus the scanning process begins. For more info, head over to the [General Usage](https://github.com/0xinfection/xsrfprobe/wiki/General-Usage) section.