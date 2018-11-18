__XSRFProbe__ is a toolkit intended to be highly flexible and customisable. Everything the scanner does can be controlled via the [`config.py`](https://github.com/0xInfection/XSRFProbe/blob/master/files/config.py) configuration file.

### XSRFProbe Configuration Variables:
XSRFProbe has got full customisation over its runtime environment. In case if you don't want to enter parameters everytime, you can head over to [`config.py`](https://github.com/0xInfection/XSRFProbe/blob/master/files/config.py) file and edit them as per your need. Now next time, when you make want to run the tool, just fire it up with `python xsrfprobe.py` and the tool will run according to your configurations set! They are as following:
- [`SITE_URL`](https://github.com/0xInfection/XSRFProbe/blob/xsrfprobe-dev/files/config.py#L18) - The main site domain which you want to scan.
- [`DEBUG_MODE`](https://github.com/0xInfection/XSRFProbe/blob/xsrfprobe-dev/files/config.py#L21) - Setting this to `False` means decreasing verbosity. This option is equivalent to supplying the [`-q/--quiet`](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#controlling-verbosity) argument.
- [`USER_AGENT`](https://github.com/0xInfection/XSRFProbe/blob/xsrfprobe-dev/files/config.py#L28) - The user agent with which you might want to run the entire scanning process. the Default value is set to `Mozilla/4.0 (compatible; MSIE 8.0; Windows NT 5.1; Trident/4.0; .NET CLR 2.0.50727; .NET CLR 3.0.4506.2152; .NET CLR 3.5.30729)`, a standard Windows browser user-agent.
- [`USER_AGENT_RANDOM`](https://github.com/0xInfection/XSRFProbe/blob/xsrfprobe-dev/files/config.py#L25) - Setting this to `True` indicates that all requests are to make by different user-agents which is [__not recommended__](https://github.com/0xinfection/xsrfprobe/wiki). This option is equivalent to [`--random-agent`](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#using-random-user-agents) argument.
- [`COOKIE_VALUE`](https://github.com/0xInfection/XSRFProbe/blob/xsrfprobe-dev/files/config.py#L35) - The cookie value which will be passed during all requests. A cookie (preferably a Session Cookie, see [why](https://github.com/0xInfection/XSRFProbe/wiki/)) is needed for complete assessment of all phases of XSRFProbe. 
- [`HEADER_VALUES`](https://github.com/0xInfection/XSRFProbe/blob/xsrfprobe-dev/files/config.py#L51)
- [`TIMEOUT_VALUE`](https://github.com/0xInfection/XSRFProbe/blob/xsrfprobe-dev/files/config.py#L60)
- [`DELAY_AMOUT`](https://github.com/0xInfection/XSRFProbe/blob/xsrfprobe-dev/files/config.py#L63)
- [`COOKIE_BASED`](https://github.com/0xInfection/XSRFProbe/blob/xsrfprobe-dev/files/config.py#L68)
- [`POST_BASED`](https://github.com/0xInfection/XSRFProbe/blob/xsrfprobe-dev/files/config.py#L79)
- [`TOKEN_CHECKS`](https://github.com/0xInfection/XSRFProbe/blob/xsrfprobe-dev/files/config.py#L83)
- [`REFERER_ORIGIN_CHECKS`](https://github.com/0xInfection/XSRFProbe/blob/xsrfprobe-dev/files/config.py#L86)
- [`FORM_SUBMISSION`](https://github.com/0xInfection/XSRFProbe/blob/xsrfprobe-dev/files/config.py#L89)
- [`REFERER_URL`](https://github.com/0xInfection/XSRFProbe/blob/xsrfprobe-dev/files/config.py#L95)
- [`ORIGIN_URL`](https://github.com/0xInfection/XSRFProbe/blob/xsrfprobe-dev/files/config.py#L99)
- [`TOKEN_GENERATION_LENGTH`](https://github.com/0xInfection/XSRFProbe/blob/xsrfprobe-dev/files/config.py#L103)
- [`EXCLUDE_URLS`](https://github.com/0xInfection/XSRFProbe/blob/xsrfprobe-dev/files/config.py#L103)
- [`OUTPUT_DIR`](https://github.com/0xInfection/XSRFProbe/blob/xsrfprobe-dev/files/config.py#L116)
- [`DISPLAY_HEADERS`](https://github.com/0xInfection/XSRFProbe/blob/xsrfprobe-dev/files/config.py#L120)
- [`SCAN_ANALYSIS`](https://github.com/0xInfection/XSRFProbe/blob/xsrfprobe-dev/files/config.py#L125)