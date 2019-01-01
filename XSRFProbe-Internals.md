## Understanding how XSRFProbe Works
XSRFProbe has various checks for detecting whether an endpoint is vulnerable to CSRF attacks.

### Types of Checks:
Following are the various checks XSRFProbe executes before declaring any endpoint as vulnerable.
1. [Origin Based Request Validation Check](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#origin-based-forgery-checks)
2. [Referer Based Request Validation Check](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#referer-based-forgery-checks)
3. [Anti-CSRF Token Detection in POST Queries](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#anti-csrf-token-detection)
4. [Anti-CSRF Token Strength Detection](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#token-strength-calculation)
5. [Anti-CSRF Token Randomness Calculation](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#token-randomness-calculation)
6. [Anti-CSRF Token Encoding Detection](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#token-encoding-detection)
7. [Session Cookie Persistence Checks](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#cookie-persistence)
8. [Cross-Site Cookie Validation Checks](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#cross-site-cookie-validation)
9. [POST-Based Request Forgery Detection on Forms](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#post-based-forgery-checks)
10. [Tampering Requests for Detection Back-End Validation](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#tampering-and-forging-requests)
11. [CSRF Proof of Concept Generation and Testing](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#generating-proof-of-concepts)
12. [POST-Scan Token Analysis of all Anti-CSRF Tokens Gathered](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#post-scan-token-analysis)

#### __Origin Based Forgery Checks__
Module: [`Origin.py`](https://github.com/0xInfection/XSRFProbe/blob/master/modules/Origin.py)

Checks on whether the site validates Cross-Origin requests. It has got 2 checks:
- First, it sets the `Origin` header similar to the same host netloc and makes the request.
- Second, it sets the `Origin` to a fake website pretending to be making a cross-origin request.

#### __Referer Based Forgery Checks__
Module: [`Referer.py`](https://github.com/0xInfection/XSRFProbe/blob/master/modules/Referer.py)
 
Checks on whether the site validates Cross-Origin Referer Header-based requests. Similarly, this too It has got 2 checks:
- First, it sets the `Referer` header similar to the same host netloc and makes the request.
- Second, it sets the `Referer` to a fake website pretending to be making a cross-origin request.

#### __Anti-CSRF Token Detection__
Module: [`Token.py`](https://github.com/0xInfection/XSRFProbe/blob/master/modules/Token.py)

Checks on whether the site validates POST requests with Anti-CSRF tokens. There are two checks for this.
- XSRFProbe first dissects the POST query and compares every parameter of the query to a [predefined list of known Anti-CSRF tokens](https://github.com/0xInfection/XSRFProbe/blob/master/files/paramlist.py). 
- It parses the POST Response for [various Anti-CSRF Token Headers](https://github.com/0xInfection/XSRFProbe/blob/master/files/paramlist.py) often used with various frameworks, and records the token.

When after these two checks, it finds a token, it starts the next subsequent check.

#### __Token Strength Calculation__
Module: [`Entropy.py`](https://github.com/0xInfection/XSRFProbe/blob/master/modules/Entropy.py)

With the token in hand, XSRFProbe goes for a basic strength check for the Anti-CSRF token. As a standard it is by default set to 5 bytes as minimum and 256 bytes as maximum token length. It compares the strength of the Token and then logs out relevant information.

#### __Token Randomness Calculation__
Module: [`Entropy.py`](https://github.com/0xInfection/XSRFProbe/blob/master/modules/Entropy.py)

Next, XSRFProbe goes for a token randomness check by calculating [Entropy](http://en.wikipedia.org/wiki/Entropy_%28information_theory%29) of the Anti-CSRF token.
> For a particular web application to be attack proof, all Anti-CSRF tokens must be of high Entropy (highly random), so that specific pattern of token generation isn't detected.

For this purpose [__Shannon Entropy__](http://bearcave.com/misl/misl_tech/wavelets/compression/shannon.html) is used. As a base standard, a token with entropy above `2.4` is considered strong and un-forgable. An entropy lower than that of `2.4`, isn't considered random enough and can be easily forged via guessing/bruteforcing.

#### __Token Encoding Detection__
Module: [`Encoding.py`](https://github.com/0xInfection/XSRFProbe/blob/master/modules/Encoding.py)

Now that we have the token, its time XSRFProbe goes for checking whether or not the token is string encoded. XSRFProbe has a very efficient module which uses regular expressions and it can easily detect almost every string encoding type easily. If XSRFProbe finds a particular token string encoded, it flags the endpoint as vulnerable. 
> If the token is some sort of encoded string hash, and not some randomly generated token, the application is most probably vulnerable in-spite of presence of CSRF tokens, since many tokens can probably be decrypted and a specific sequence of token generation can be predicted.

#### __Cookie Persistence__
Module: [`Persistence.py`](https://github.com/0xInfection/XSRFProbe/blob/master/modules/Persistence.py)

XSRFProbe has also got significant checks for testing cookie validation and relative persistence. This is a crucial step and XSRFProbe has got two different checks which can detect a persistent cookie by:
- Parsing the cookies for the [`expires`](https://www.owasp.org/index.php/Testing_for_cookies_attributes_(OTG-SESS-002)#Black_Box_Testing) flag. Once the flag is found, XSRFProbe now extracts the timestamp value from the cookie and determines how long the cookie is persistent.
- The second check implemented is by observing the variation of the `Set-Cookie` header under different user-agents.

> The module works most efficiently when you supply a cookie with the [`-c/--cookie`](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#adding-cookies) argument.

#### __Cross Site Cookie Validation__
Module: [`Cookie.py`](https://github.com/0xInfection/XSRFProbe/blob/xsrfprobe-dev/modules/Cookie.py)

Next, XSRFProbe goes about parsing the cookies found for [`SameSite Flags`](https://www.owasp.org/index.php/SameSite). If a Cross-Origin session cookie is found without a [`SameSite Flag`](http://www.sjoerdlangkemper.nl/2016/04/14/preventing-csrf-with-samesite-cookie-attribute/) Attribute, XSRFProbe declares the endpoint as vulnerable. This is yet another highly crucial step in detecting possible cross site request forgeries and XSRFProbe make three consecutive requests to confirm this vulnerability. 
- First, it sets the `Referer` header similar to the same host netloc, sets the cookie and makes the GET/POST request.
- Second, it sets the `Referer` header to a fake website so as to pretend making a cross-origin request, this time without the cookie.
- And finally, comes the highly crucial check, it sets the `Referer` header to a fake website, pretending to be a Cross-Origin request, but this time with the cookie value supplied. 🙃

And finally by context analysis of all three request responses, XSRFProbe determines whether an endpoint is vulnerable to CSRF attacks.

#### __POST-Based Forgery Checks__
Module: [`CheckPOST.py`](https://github.com/0xInfection/XSRFProbe/blob/xsrfprobe-dev/modules/Checkpost.py)

XSRFProbe gathers all forms it finds in every pages it crawls and stores them. Now, it makes requests pretending to be __3 different users submitting the same form__, for determining an end-point as vulnerable.
- First, it makes a normal request and submits the form as User 1, check if a Anti-CSRF token is present in the request, and takes note of the response content.
- Second, it makes another request and submits the same form as User 2, checking for any Anti-CSRF Token presence in request, and takes note of response content. Similarly it makes a third request.

Next it compares the response content via [__Ratcliff-Obershelp Algorithm__](http://wstoop.co.za/ratcliff.php) and determines the number of differences between response lengths.

If XSRFProbe notices considerable response differences via the algorithm, it flags the endpoint as vulnerable to POST-Based Request Forgery attack.

#### __Tampering and Forging Requests__
Module: [`Tamper.py`](https://github.com/0xInfection/XSRFProbe/blob/xsrfprobe-dev/modules/Tamper.py)

Next, XSRFProbe proceeds for tampering and forging special requests for determining whether there is proper back-end validation. To do so, XSRFProbe has got another of 3 sets of checks for determining vulnerability. Here you go:
- First, XSRFProbe tampers the token by __index removal__, meaning, it removes a character from the Anti-CSRF token, and matches the response content with a normal request's response body.
- Secondly, it goes for tampering the token string by __index replacement__, which means it replaces a single character from a specific index and replaces it with another character, so as to keep the token length same and makes the request. Again the usual comparison takes place.
- And finally, XSRFProbe entirely removes the Anti-CSRF token parameter from the POST query and makes the request. 

This time too a comparison takes place between all response contents received and XSRFProbe does the relevant flagging if a vulnerable endpoint is noticed.

#### __Generating Proof of Concepts__
Module: [`Generator.py`](https://github.com/0xInfection/XSRFProbe/blob/master/modules/Generator.py)

Now as we have the vulnerability detected, XSRFProbe will now proceed for generating custom PoCs (Proof of Concepts) for the related vulnerability detected. This module has 2 different submodules:
- __Normal PoC Generator:__ This sub-module generates a PoC form which require user-interaction. This allows you to fill up the form fields by yourself/victim and submit the request __manually__.
- __Malicious PoC Generator:__ This sub-module comes into play when you supply the [`--malicious`](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#generating-malicious-poc-forms) argument and let's you generate PoC forms (malicious) which can be used in real-world exploitation. This module will prompt you to enter the default values of those form fields required and generates auto-submit forms which does __not require any user interaction__ (as soon as you open the form, it will be automatically submitted).

#### __Post-Scan Token Analysis__
Module: [`Analysis.py`](https://github.com/0xInfection/XSRFProbe/blob/master/modules/Analysis.py)

And here comes the bonus part, the post-scan token analysis. After all the scanning and detection phases are complete, XSRFProbe now analyses the Anti-CSRF tokens gathered during all requests. This module has 2 functions:
- Computing the [Edit Distance](https://en.wikipedia.org/wiki/Edit_distance) of tokens via the Optimal Alignment Distance Algorithm or the [__Damerau-Levenshtein Algorithm__](https://en.wikipedia.org/wiki/Damerau%E2%80%93Levenshtein_distance). If the edit distance ratio calculated is less than half than half the length of the Anti-CSRF token, this means the Anti-CSRF token isn't quite strong, since only half of the Anti-CSRF token is generated (dynamic) and other half is known (static).
- Detecting the pattern of Anti-CSRF Token generation as well as the static part and dynamic part (if any) of the Anti-CSRF tokens.

So this was all about how XSRFProbe works under the hood. The source is highly documented and if you like you can go through the [source code](https://github.com/0xInfection/XSRFProbe) to understand some relevant points how this tool works.