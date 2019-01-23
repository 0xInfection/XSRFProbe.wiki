Welcome to the [__XSRFProbe Wiki__](https://github.com/0xinfection/xsrfprobe/wiki/)!

<img src="https://i.imgur.com/9R5cXB6l.png" alt="xsrf-logo">

Lets get started with the documentation!
### [Getting Started](https://github.com/0xInfection/XSRFProbe/wiki/Getting-Started)
Knowing the basics and compatibilities and setting XSRFProbe up.
- [Compatibility](https://github.com/0xInfection/XSRFProbe/wiki/Getting-Started#compatibility)
    - [Python Versions](https://github.com/0xInfection/XSRFProbe/wiki/Getting-Started#python-versions)
    - [Operating Systems](https://github.com/0xInfection/XSRFProbe/wiki/Getting-Started#operating-systems)
    - [Colors](https://github.com/0xInfection/XSRFProbe/wiki/Getting-Started#colors)
    - [Dependencies](https://github.com/0xInfection/XSRFProbe/wiki/Getting-Started#dependencies)
- [Installation](https://github.com/0xInfection/XSRFProbe/wiki/Getting-Started#installation)

### Using XSRFProbe
Documentation about using XSRFProbe for a general as well as an advanced user. 
- [__General Usage__](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage)
    - [XSRFProbe Arguments List](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#arguments-list)
    - [Testing a Single Endpoint](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#testing-a-single-endpoint)
    - [Crawling the Site](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#crawling-the-site)
    - [Adding Cookies for Requests](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#adding-cookies)
    - [Using Custom User-Agent](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#custom-user-agent)
    - [HTTP Request Timeout](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#request-timeout)
    - [HTTP Request Delay](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#request-delay)
    - [Using Custom HTTP Headers](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#custom-http-headers)
    - [Using Random User-Agents](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#using-random-user-agents)
    - [Form Field Character Generation](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#character-generation)
    - [Excluding Out of Scope Directories](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#excluding-directories)
    - [Controlling Verbosity](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#controlling-verbosity)
    - [Generating Malicious Forms](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#generating-malicious-poc-forms)
    - [Skipping PoC Generation](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#skip-poc-generation) 
    - [Skipping Post-Scan Analysis](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#skip-post-scan-analysis)
    - [Specifying Output Directory](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#specifying-output-directory)
    - [Updating XSRFProbe](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#updating-xsrfprobe)
    - [XSRFProbe Version](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#xsrfprobe-version)
- [__Advanced Usage__](https://github.com/0xInfection/XSRFProbe/wiki/Advanced-Usage)
    - [Environment Configuration Variables](https://github.com/0xInfection/XSRFProbe/wiki/Advanced-Usage#xsrfprobe-configuration-variables)

### [Some Common FAQs](https://github.com/0xInfection/XSRFProbe/wiki/FAQs)
Discussions and answers to questions on topics which a user should understand.
- [Why should I supply cookies?](https://github.com/0xInfection/XSRFProbe/wiki/FAQs#why-should-i-supply-cookies)
- [Why is using random-user-agents not recommended?](https://github.com/0xInfection/XSRFProbe/wiki/FAQs#why-is-using-random-user-agents-not-recommended)
- [What if I want my own custom headers while making requests?](https://github.com/0xInfection/XSRFProbe/wiki/FAQs#what-if-i-want-my-own-custom-headers-while-making-requests)
- [What is the buzz about form field generation?](https://github.com/0xInfection/XSRFProbe/wiki/FAQs#what-is-the-buzz-about-form-field-generation)
- [I have some directories which I don't want to scan, is it possible?](https://github.com/0xInfection/XSRFProbe/wiki/FAQs#i-have-some-directories-which-i-dont-want-to-scan-is-it-possible)
- [During scanning I received a `HTTPError`, what happened?](https://github.com/0xInfection/XSRFProbe/wiki/FAQs#during-scanning-i-received-a-httperror-what-happened)
- [I am getting `VULNERABLE` in various endpoints, but they're not. Why?](https://github.com/0xInfection/XSRFProbe/wiki/FAQs#i-am-getting-vulnerable-in-various-endpoints-but-theyre-not-why)
- [How do I know if this tool actually works?](https://github.com/0xInfection/XSRFProbe/wiki/FAQs#how-do-i-know-if-this-tool-actually-works-where-can-i-test-it)
- [Are there different color codes?](https://github.com/0xInfection/XSRFProbe/wiki/FAQs#are-there-different-colour-codes)

### [XSRFProbe Internals](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals)
Documentation on how XSRFProbe works, its test cases, checks and accuracy. Intended for developers exclusively.
- [The Generalised Workflow](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#understanding-how-xsrfprobe-works)
    - [Types of Checks](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#types-of-checks)
        - [Origin Based Forgery Checks](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#origin-based-forgery-checks)
        - [Referer Based Forgery Checks](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#referer-based-forgery-checks)
        - [Anti-CSRF Token Detection](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#anti-csrf-token-detection)
        - [Token Strength Calculation](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#token-strength-calculation)
        - [Token Randomness Calculation](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#token-randomness-calculation)
        - [Token Encoding Detection](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#token-encoding-detection)
        - [Cookie Persistence](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#cookie-persistence)
        - [Cookie Flag Checks](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#cookie-flags-checks)
        - [POST-Based Request Forgery Checks](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#post-based-forgery-checks)
        - [Request Tampering and Forging](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#tampering-and-forging-requests)
        - [Generating Custom PoCs](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#generating-proof-of-concepts)
        - [Post-Scan Analysis](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#post-scan-token-analysis)

### [Contributing](https://github.com/0xInfection/XSRFProbe/wiki/Contributing)
Documentation on tips, and guidelines how a developer should contribute to XSRFProbe.
- [Contributing to XSRFProbe](https://github.com/0xInfection/XSRFProbe/wiki/Contributing)
    - [Conditions](https://github.com/0xInfection/XSRFProbe/wiki/Contributing#conditions)
    - [New Pull Requests](https://github.com/0xInfection/XSRFProbe/wiki/Contributing#for-new-pull-requests)
    - [Coding Style Tips](https://github.com/0xInfection/XSRFProbe/wiki/Contributing#code-contribution-tips)

### [Reporting Bugs](https://github.com/0xInfection/XSRFProbe/wiki/Contributing)
Guidelines on how you should submit bugs.
- [Before Submission](https://github.com/0xInfection/XSRFProbe/wiki/Reporting-Bugs#before-submitting)
- [How to Submit](https://github.com/0xInfection/XSRFProbe/wiki/Reporting-Bugs#how-to-submit-bugs)
    - [Avoiding Duplicates](https://github.com/0xInfection/XSRFProbe/wiki/Reporting-Bugs#avoid-duplicates)
    - [Full Description](https://github.com/0xInfection/XSRFProbe/wiki/Reporting-Bugs#full-description)
    - [Runtime Environment](https://github.com/0xInfection/XSRFProbe/wiki/Reporting-Bugs#your-environment)
    - [Reproduction Steps](https://github.com/0xInfection/XSRFProbe/wiki/Reporting-Bugs#reproduction-steps)
    - [Potential Cause/Fix](https://github.com/0xInfection/XSRFProbe/wiki/Reporting-Bugs#potential-causefix)