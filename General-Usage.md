### Arguments List:
```
usage: xsrfprobe -u <url> <args>

Required Arguments:
  -u URL, --url URL     Main URL to test

Optional Arguments:
  -c COOKIE, --cookie COOKIE
                        Cookie value to be requested with each successive
                        request. If there are multiple cookies, separate them
                        with commas. For example: `-c PHPSESSID=i837c5n83u4,
                        _gid=jdhfbuysf`.
  -o OUTPUT, --output OUTPUT
                        Output directory where files are stored. Default is the
                        `xsrfprobe-output/` folder.
  -d DELAY, --delay DELAY
                        Time delay between requests in seconds. Default is zero.
  -q, --quiet           Set the DEBUG mode to quiet. Report only when
                        vulnerabilities are found.
  -H HEADERS, --headers HEADERS
                        Comma separated list of custom headers you'd want to
                        use. For example: `--headers "Accept=text/php,
                        X-Requested-With=XHR"`.
  -v, --verbose         Increase the verbosity of the output (e.g., -vv is more
                        than -v).
  -t TIMEOUT, --timeout TIMEOUT
                        HTTP request timeout value in seconds (int or float).
                        Example: `--timeout 10.0`. Default is 7.
  -E EXCLUDE, --exclude EXCLUDE
                        Comma-separated paths / a file containing paths
                        (newline separated) to exclude when crawling.
  --user-agent USER_AGENT
                        Custom user-agent to be used. Only one user-agent can
                        be specified.
  --max-chars MAXCHARS  Maximum character length for generated token values.
                        Default value is 6.
  --crawl               Crawl the whole site and simultaneously test all
                        discovered endpoints for CSRF.
  --max-urls MAX_URLS   Maximum number of URLs to crawl (with --crawl). 0 means
                        unlimited. Default: 200.
  --max-depth MAX_DEPTH Maximum link depth to crawl from the seed URL (with
                        --crawl). 0 means unlimited. Default: 5.
  --crawl-timeout CRAWL_TIMEOUT
                        Wall-clock time budget for crawling in seconds (with
                        --crawl). 0 means unlimited. Default: 0.
  --no-analysis         Skip the Post-Scan Analysis of Tokens gathered during
                        requests.
  --skip-poc            Skip the PoC Form Generation of POST-Based CSRFs.
  --no-verify           Do not verify SSL certificates with requests.
  --debug               Print out requests and responses while making requests.
  --random-agent        Use random user-agents for making requests.
  --json                Output the results into a JSON file (report.json).
  --force-header-tests  Run Referer/Origin header tests even when an anti-CSRF
                        token is confirmed enforced (research/opt-in only).
  --version             Display the version of XSRFProbe and exit.

Browser Integration:
  --browser             Enable headless Firefox for SameSite and other
                        browser-dependent tests.
  --auto-validate-poc   Auto-validate generated PoC files in the headless
                        browser (implies --browser).
  --geckodriver-path GECKODRIVER_PATH
                        Path to the geckodriver binary. Default: assumes
                        geckodriver is in PATH.
  --browser-timeout BROWSER_TIMEOUT
                        Page load timeout for the headless browser in seconds.
                        Default: 30.
  --enum-subdomains     Enable subdomain enumeration via crt.sh for the
                        SameSite=Strict sibling-domain bypass test.
  --no-form-submit      Do not submit forms during scanning. Only perform
                        passive token detection.
```
### Testing A Single Endpoint
Option: `-u` or `--url`

The main URL of the site you want to scan. This might be either a URL endpoint or the first level domain itself.
```
xsrfprobe -u http://example.com/testcsrf.php
```
### Crawling The Site
Option: `--crawl`

This option turns on XSRFProbe's built-in crawler to dynamically discover and simultaneously test every in-scope endpoint. The crawler is a deterministic same-origin BFS engine: it stays on the target's origin, normalises paths, and de-duplicates URLs that differ only by a numeric id or title so paginated/per-item pages are treated as a single target. It also filters out junk links (tracking parameters, share buttons, `logout`, infinite calendar pages, and off-site social links).
```
xsrfprobe -u http://example.com --crawl
```
> __WARNING:__ XSRFProbe generates a considerable amount of requests against the target, so be careful while using this option.

### Bounding The Crawl
Options: `--max-urls` (default `200`), `--max-depth` (default `5`), `--crawl-timeout` (default `0`)

The crawl is bounded so it never runs until the queue drains. You can cap the number of URLs fetched, the link depth from the seed, and a wall-clock budget in seconds. A value of `0` means unlimited for any of them.
```
xsrfprobe -u http://example.com --crawl --max-urls 500 --max-depth 3 --crawl-timeout 120
```
> __NOTE:__ These options are only meaningful together with `--crawl`.

### Adding Cookies
Option: `-c` or `--cookie`

This option lets you supply a comma separated list of custom cookies to be used during all requests. See the [FAQs](https://github.com/0xInfection/XSRFProbe/wiki/FAQs#why-should-i-supply-cookies) for why you should supply cookies.
```
xsrfprobe -u http://example.com/testcsrf.php -c "SESSION_ID=i837c5n83u4e84cry9e4, _gid=jdhfbuysfcefjbhiiwer"
```
### Custom User-Agent
Option: `--user-agent`

This option lets you supply a custom user-agent value. For example, to make requests as the Googlebot crawler:
```
xsrfprobe -u http://example.com/testcsrf.php --user-agent "Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)"
```
### Request Timeout
Option: `-t` or `--timeout` | Default: `7 seconds`

Specify how many seconds to wait before considering an HTTP(S) request timed out. The value may be an integer or a floating point decimal.
```
xsrfprobe -u http://example.com/testcsrf.php --timeout 10
```
### Request Delay
Option: `-d` or `--delay` | Default: `0 seconds`

Specify how many seconds to hold between each request. Useful against load-balancers or a WAF. The value may be an integer or a floating point decimal.
```
xsrfprobe -u http://example.com/testcsrf.php -d 2
```
### Custom HTTP Headers
Option: `-H` or `--headers`

Supply a comma separated list of custom headers to be used during all requests.
```
xsrfprobe -u http://example.com/testcsrf.php --headers "Accept=text/php, DNT=1"
```
> __NOTE:__ The additional headers you supply are appended to a set of default headers. For more info, see the [FAQs](https://github.com/0xInfection/XSRFProbe/wiki/FAQs#what-if-i-want-my-own-custom-headers-while-making-requests).

### Using Random User-Agents
Option: `--random-agent`

This option makes requests using a random user-agent per request.
```
xsrfprobe -u http://example.com/testcsrf.php --random-agent
```
> __NOTE:__ Using this argument is __NOT RECOMMENDED__ when you supply a cookie with `--cookie`. See the [FAQs](https://github.com/0xInfection/XSRFProbe/wiki/FAQs#why-is-using-random-user-agents-not-recommended) for details.

### Character Generation
Option: `--max-chars` | Default: `6`

This option sets the character length of the values XSRFProbe generates when filling form fields and forging synthetic token values during the tamper tests.
```
xsrfprobe -u http://example.com/testcsrf.php --max-chars 10
```
> __NOTE:__ The length of submitted strings can matter. For more info, see the [FAQs](https://github.com/0xInfection/XSRFProbe/wiki/FAQs#what-about-form-field-generation).

### Excluding Directories
Option: `-E` or `--exclude`

Supply a comma separated list of directories that are out of scope and should not be scanned. Alternatively, pass a path to a file containing one path per line.
```
xsrfprobe -u http://example.com --crawl --exclude "sensitive_dir/, dontscanme/"
```
> __NOTE:__ The `--crawl` option must be supplied alongside `--exclude`. When testing a single endpoint, this option has no effect.

### Skipping Form Submission
Option: `--no-form-submit`

By default XSRFProbe submits forms to actively probe token validation. This option turns submissions off and performs only passive token detection from responses.
```
xsrfprobe -u http://example.com/testcsrf.php --no-form-submit
```
> __NOTE:__ Passive-only mode will miss most POST-Based CSRF cases; use it when you want a low-noise, read-only pass.

### Controlling Verbosity
Options: `-v`/`--verbose`, `-q`/`--quiet`

Use `-v` to increase verbosity (`-vv` is more than `-v`) and expose the per-test reasoning. Use `-q`/`--quiet` for minimal output, reporting only when a vulnerability is found.
```
xsrfprobe -u http://example.com/testcsrf.php -vv
xsrfprobe -u http://example.com/testcsrf.php --quiet
```

### Generating Malicious PoC Forms
XSRFProbe automatically generates tailored proof-of-concept payloads for every proven bypass, scoped to the form's method, enctype and the specific finding. This includes auto-submitting forms that require __no user interaction__, alongside `iframe`, `XHR`/`fetch`, method-override and `Content-Type` bypass variants. See [Proof of Concept Generation](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#proof-of-concept-generation) for the full list.

### Skipping Proof of Concept Generation
Option: `--skip-poc`

This option skips PoC generation for POST-Based CSRF vulnerable forms.
```
xsrfprobe -u http://example.com/testcsrf.php --skip-poc
```
### Skip Post-Scan Analysis
Option: `--no-analysis`

This option skips the post-scan analysis of tokens gathered during requests.
```
xsrfprobe -u http://example.com/testcsrf.php --no-analysis
```
### Forcing Referer/Origin Tests
Option: `--force-header-tests`

By default XSRFProbe skips Referer/Origin header tests once an anti-CSRF token is confirmed to be enforced (a bypass request would still carry a valid token and produce a false positive). This flag forces those tests to run anyway.
```
xsrfprobe -u http://example.com/testcsrf.php --force-header-tests
```
> __NOTE:__ Research/opt-in only. On token-protected endpoints these results are false positives.

### Disabling SSL Verification
Option: `--no-verify`

This option disables SSL certificate verification, useful when testing a web-app with a self-signed certificate.
```
xsrfprobe -u https://example.com/testcsrf.php --no-verify
```
### Debugging Requests
Option: `--debug`

This option prints out the requests and responses as they are made, which is handy for understanding what the engine is doing under the hood.
```
xsrfprobe -u http://example.com/testcsrf.php --debug
```
### Browser Integration
Options: `--browser`, `--auto-validate-poc`, `--geckodriver-path`, `--browser-timeout`, `--enum-subdomains`

XSRFProbe can drive a headless Firefox instance (via geckodriver) to run browser-dependent checks that cannot be performed with raw requests — chiefly the [SameSite bypass tests](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#browser-based-samesite-bypasses-s). With `--auto-validate-poc`, each generated PoC is opened in the browser and re-checked against the success baseline to confirm it actually fires.
```
xsrfprobe -u http://example.com/testcsrf.php --browser --auto-validate-poc
```
- `--geckodriver-path` points to the geckodriver binary (defaults to whatever is on your `PATH`).
- `--browser-timeout` sets the page-load timeout in seconds (default `30`).
- `--enum-subdomains` enables crt.sh subdomain enumeration for the `SameSite=Strict` sibling-domain (`S3`) test.

> __NOTE:__ Browser integration requires Firefox and geckodriver to be installed.

### JSON Output
Option: `--json`

This option writes a structured `report.json` (findings grouped by endpoint with severity, exploitability, evidence, discovered tokens and PoC paths) into the output directory.
```
xsrfprobe -u http://example.com/testcsrf.php --json
```
### Specifying Output Directory
Option: `-o` or `--output` | Default: `xsrfprobe-output/`

This option sets the directory where output is stored. Results are keyed per host, so files land in `<output>/<hostname>/`. After a scan, XSRFProbe prints a summary of findings, strengths and generated PoCs to the terminal, and writes:
- `report.json` — the full structured report (only when `--json` is supplied).
- Generated PoC HTML files — one per proven bypass (unless `--skip-poc` is supplied).

Warnings and errors encountered during the run are also written to `errors.log` in the working directory.
```
xsrfprobe -u http://example.com/testcsrf.php -o /path/to/output
```
### XSRFProbe Version
Option: `--version`

This option displays the current version of XSRFProbe and exits.
```
xsrfprobe --version
```
