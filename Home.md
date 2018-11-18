Welcome to the [__XSRFProbe Wiki__](https://github.com/0xinfection/xsrfprobe/wiki/)!

<img src="https://i.imgur.com/PCZPfg8l.png" alt="xsrf-logo">

Lets get started with the documentation!
### [Getting Started](https://github.com/0xInfection/XSRFProbe/wiki/Getting-Started)
- [Compatibility](https://github.com/0xInfection/XSRFProbe/wiki/Getting-Started#compatability)
    - [Python Versions](https://github.com/0xInfection/XSRFProbe/wiki/Getting-Started#python-versions)
    - [Operating Systems](https://github.com/0xInfection/XSRFProbe/wiki/Getting-Started#operating-systems)
    - [Colors](https://github.com/0xInfection/XSRFProbe/wiki/Getting-Started#colors)
    - [Dependencies](https://github.com/0xInfection/XSRFProbe/wiki/Getting-Started#dependencies)
- [Installation](https://github.com/0xInfection/XSRFProbe/wiki/Getting-Started#installation)

### Using XSRFProbe
- [__General Usage__](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage)
    - [XSRFProbe Arguments List](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#arguments-list)
    - [Adding the Main Domain](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#the-main-domain)
    - [Adding Cookies for Requests](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#adding-cookies)
    - [Using Custom User-Agent](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#custom-user-agent)
    - [HTTP Request Timeout](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#request-timeout)
    - [HTTP Request Delay](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#request-delay)
    - [Using Custom HTTP Headers](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#custom-http-headers)
    - [Using Random User-Agents](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#using-random-user-agents)
    - [Form Field Character Generation](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#character-generation)
    - [Excluding Out of Scope Directories](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#excluding-directories)
    - [Controlling Verbosity](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#controlling-verbosity)
    - [Skipping Post-Scan Analysis](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#skip-post-scan-analysis)
    - [Updating XSRFProbe](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#updating-xsrfprobe)
    - [XSRFProbe Version](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#xsrfprobe-version)
- [__Advanced Usage__](https://github.com/0xInfection/XSRFProbe/wiki/Advanced-Usage)
    - [Environment Configuration Variables](https://github.com/0xInfection/XSRFProbe/wiki/Advanced-Usage#xsrfprobe-configuration-variables)

### [XSRFProbe Internals](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals)
- [Understanding how XSRFProbe Works Under the Hood](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#understanding-how-xsrfprobe-works)
    - [Types of Checks](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#types-of-checks)
        - [Origin Based Forgery Checks](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#origin-based-forgery-checks)
        - [Referer Based Forgery Checks](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#referer-based-forgery-checks)
        - [Anti-CSRF Token Detection](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#anti-csrf-token-detection)
        - [Token Strength Calculation](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#token-strength-calculation)
        - [Token Randomness Calculation](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#token-randomness-calculation)
        - [Cookie Persistence](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#cookie-persistence)
        - [Cookie Flag Checks](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#cookie-flags-checks)
        - [POST-Based Request Forgery Checks](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#post-based-forgery-checks)
        - [Request Tampering and Forging](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#tampering-and-forging-requests)
        - [Post-Scan Analysis](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#post-scan-token-analysis)

### Contributing
- [Contributing to XSRFProbe](https://github.com/0xInfection/XSRFProbe/wiki/Contributing)
    - [Conditions](https://github.com/0xInfection/XSRFProbe/wiki/Contributing#conditions)
    - [New Pull Requests](https://github.com/0xInfection/XSRFProbe/wiki/Contributing#for-new-pull-requests)
    - [Coding Style Tips](https://github.com/0xInfection/XSRFProbe/wiki/Contributing#code-contribution-tips)

### Reporting Bugs
This is a beta release , and I know ofc that there will be bugs, feel free to voice you concerns via the [issue-tracker](https://github.com/0xinfection/xsrfprobe/issues/) on GitHub. However, if it is a dependency issue, you must state:
- Whether you've followed the installation steps correctly.
- Whether you're using Python version 3.x or not. 
- The Operating System you're running XSRFProbe on.
- A complete trace output of what the error is.
issues raised without these infos are likely not to be attended to.