## Some Important FAQs
### Why should I supply cookies?
Many of XSRFProbe's checks depend on an authenticated session to be meaningful:
- The [token tampering tests](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#token-tampering-tests-t) need a valid session to prove a token can be omitted, replayed or forged.
- The [cookie & SameSite checks](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#cookie--samesite-checks-c) assess the session cookie's cross-site posture.

Both of which are crucial to a successful CSRF attack.
> For a basic and a successful CSRF attack, an attacker needs to get the user's session cookies or trick the user into doing something unsavoury that will generate a Cross-Origin request and make changes using the session of the victim provided that the site which you're scanning should provide the user with long duration session tokens explicitly. 
So it is recommended, that for a thorough assessment of the attack scenario, you should supply a valid cookie (preferably a session cookie).

Another scenario where cookies could be useful is when it gives you an elevated privilege on the site. The cookie you supply will help identify that you're a registered user on the site. This is useful for sites where unless you login, you really don't have access to much of the site (eg. Social Networking sites, e-commerce sites, etc). 

### Why is using random-user-agents not recommended?
XSRFProbe usually uses a single [default user-agent](https://github.com/0xInfection/XSRFProbe/blob/master/xsrfprobe/files/config.py) pretending to be a legitimate Windows 10 Chrome browser. Using random user-agents is not recommended since, with each iterating request, if the user-agent changes, it might lead to triggering some security mechanisms which in turn might lead to detection (that you are using some kind of automated scanner) and might ultimately lead to IP blocking.

### What if I want my own custom headers while making requests?
You can of course set additional headers to the basic existing set of headers using the [`--headers`](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#custom-http-headers) argument. XSRFProbe ships with a default user-agent and set of headers to accurately impersonate a standard browser:
```
USER_AGENT = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/126.0.0.0 Safari/537.36"

HEADER_VALUES = {
    "Accept": "text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.9",
    "Accept-Language": "en-US,en;q=0.9",
    "Accept-Encoding": "gzip, deflate, br",
    "Sec-Fetch-Mode": "navigate",
    "DNT": "1",
    "Connection": "close",
}
```
However it is also possible to use a whole new complete set of headers. You can simply head over to the [configuration file](https://github.com/0xInfection/XSRFProbe/blob/master/xsrfprobe/files/config.py) and edit `HEADER_VALUES` as per the syntax of a standard Python dictionary as follows:
1. Your header field name should be the key.
2. A field value should be assigned to the key.

For example, if you want to assign the `Max-Forwards` header field with a value of 10, and cache content, you'll do something like this.
```
HEADER_VALUES = {
    "Max-Forwards": "10",
    "Cache": "Pragma",
}
```
### What about form field generation?
XSRFProbe has got multiple checks before declaring any endpoint as vulnerable. If a form is found, it will make requests and submit the form at least three times for checking basic POST-Based Request Forgery (See [XSRFProbe Internals](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals) for more info). 

So as you can understand, the more the form field string generation length, the more stress it causes to the site. So choosing the string length for form filling wisely is crucial.

### I have some directories which I don't want to scan, is it possible?
Absolutely. There are often sensitive directories on a website which you might not want XSRFProbe to access, we understand that. So just simply stating a comma separated list of the directories via the argument [`-E/--exclude`](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#excluding-directories) will do the magic. You also can head over to the [configuration file](https://github.com/0xInfection/XSRFProbe/blob/master/xsrfprobe/files/config.py) and edit the `EXCLUDE_DIRS` variable as per the syntax of a Python List.
```
EXCLUDE_DIRS = ['dontscanme/', 'sensitive/', 'notraffic/'] 
```

### During scanning I received a `HTTPError`, what happened?
It means XSRFProbe has successfully DoS'ed the site, by sending a horde of requests which the site couldn't handle. Usually the following 2 HTTP Error codes are encountered:
- [HTTP 503 (Service Unavailable)](https://tools.ietf.org/html/rfc7231#section-6.6.4) - XSRFProbe has most probably DoS'ed the site, hence the Internal Error.
- [HTTP 429 (Too Many Requests)](https://tools.ietf.org/html/rfc6585#section-4) - Temporary ban on for making too many requests within short time. Using [`--random-agent`](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#using-random-user-agents) will help you avoid this error.

### I am getting __`VULNERABLE`__ in various endpoints, but they're not. Why?
False positives are rare but possible. The engine works hard to avoid them: it builds a [success baseline](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#the-scan-pipeline) from repeated submissions, uses a forged-token probe to confirm the server actually validates tokens, and skips body-diff bypass tests on *non-discriminative* endpoints (where a real submission can't be told apart from a page load). Referer/Origin tests are also skipped once token protection is confirmed, since a bypass request would still carry a valid token. If you still see a suspicious result, re-run with `-v` to inspect the per-test reasoning.

#### How do I know if this tool actually works? Where can I test it?
Eager to test XSRFProbe? There are actually a lot of test websites on which you can test this tool. Below are a few sites and pages where you can test it:
- http://webscantest.com/csrf/token.php - CSRF Token Reuse Demonstration (Replay Attacks).
- http://webscantest.com/csrf/csrfpost.php - POST-Based CSRF Demonstration.
- https://hack.me/101991/login-csrf-concept.html - Hack Me Login CSRF Concept Demonstration. 

### Are there different colour codes?
No — XSRFProbe deliberately uses plain text so the output looks the same on every terminal and OS. Instead of colours, log lines carry a level marker (`[*]` info/progress, `[+]` success, `[!]` warning, `[-]` error, `[~]` debug), and the final summary grades each finding as `HIGH`, `MEDIUM` or `LOW` in the severity table (with strengths listed separately).

Keep a watch on this repository for further development.