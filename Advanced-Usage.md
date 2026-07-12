__XSRFProbe__ is a toolkit intended to be highly flexible and customisable. Everything the scanner does can be controlled via the [`config.py`](https://github.com/0xInfection/XSRFProbe/blob/master/xsrfprobe/files/config.py) configuration file.

### XSRFProbe Configuration Variables:
If you don't want to pass parameters on every run, you can edit [`config.py`](https://github.com/0xInfection/XSRFProbe/blob/master/xsrfprobe/files/config.py) directly and set your defaults there. Most command-line arguments simply overwrite one of these variables at startup, so anything you can do with a flag you can also pin as a default here.

The following are the options you can modify according to your needs:

#### Scan target & crawling
- `SITE_URL` - The main site/endpoint to scan. Set by [`-u/--url`](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#testing-a-single-endpoint).
- `CRAWL_SITE` - Whether to crawl the site. Setting this to `True` is equivalent to supplying [`--crawl`](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#crawling-the-site).
- `CRAWL_MAX_URLS` - Hard cap on the number of URLs fetched while crawling (`0` = unlimited). Default `200`. Equivalent to [`--max-urls`](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#bounding-the-crawl).
- `CRAWL_MAX_DEPTH` - Maximum link depth from the seed URL (`0` = unlimited). Default `5`. Equivalent to [`--max-depth`](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#bounding-the-crawl).
- `CRAWL_TIMEOUT` - Wall-clock budget for crawling in seconds (`0` = unlimited). Default `0`. Equivalent to [`--crawl-timeout`](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#bounding-the-crawl).
- `EXCLUDE_DIRS` - A Python list of directories to exclude from the scan. Equivalent to [`-E/--exclude`](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#excluding-directories).

#### Requests & identity
- `USER_AGENT` - The user-agent used for requests. Defaults to a standard Chrome-on-Windows-10 string. Equivalent to [`--user-agent`](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#custom-user-agent).
- `USER_AGENT_RANDOM` - When `True`, each request uses a different user-agent ([__not recommended__](https://github.com/0xInfection/XSRFProbe/wiki/FAQs#why-is-using-random-user-agents-not-recommended)). Equivalent to [`--random-agent`](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#using-random-user-agents).
- `COOKIE_VALUE` - A list of cookies passed with every request. A session cookie is recommended for a complete assessment ([see why](https://github.com/0xInfection/XSRFProbe/wiki/FAQs#why-should-i-supply-cookies)). Equivalent to [`-c/--cookie`](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#adding-cookies).
- `HEADER_VALUES` - A Python dictionary of default headers. Headers supplied via [`-H/--headers`](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#custom-http-headers) are appended to this set.
- `TIMEOUT_VALUE` - HTTP request timeout in seconds. Default `7`. Equivalent to [`-t/--timeout`](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#request-timeout).
- `DELAY_VALUE` - Delay between requests in seconds. Default `0`. Equivalent to [`-d/--delay`](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#request-delay).
- `VERIFY_CERT` - Whether to verify SSL certificates. Setting this to `False` is equivalent to [`--no-verify`](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#disabling-ssl-verification).

#### Which tests run
- `TOKEN_CHECKS` - Toggles anti-CSRF [token presence and tamper tests](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#token-tampering-tests-t). Recommended `True`.
- `REFERER_ORIGIN_CHECKS` - Toggles the [Referer](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#referer-validation-checks-r) and [Origin](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#origin-validation-checks-o) header checks. Recommended `True`.
- `COOKIE_BASED` - Toggles the [cookie & SameSite checks](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#cookie--samesite-checks-c). Recommended `True`; supply a cookie for full efficiency.
- `FORM_SUBMISSION` - When `True` (default) forms are actively submitted to probe token validation. Setting it to `False` performs passive-only token detection and misses most POST-Based CSRFs. Equivalent to [`--no-form-submit`](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#skipping-form-submission).
- `FORCE_HEADER_TESTS` - Forces Referer/Origin tests to run even when a token is confirmed enforced (research/opt-in only). Equivalent to [`--force-header-tests`](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#forcing-refererorigin-tests).
- `SCAN_ANALYSIS` - Toggles the [post-scan token predictability analysis](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#post-scan-token-analysis-a). Setting to `False` is equivalent to [`--no-analysis`](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#skip-post-scan-analysis).
- `POC_GENERATION` - Toggles [PoC generation](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#proof-of-concept-generation) for proven bypasses. Setting to `False` is equivalent to [`--skip-poc`](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#skipping-proof-of-concept-generation).

#### Detection engine tuning
- `SIMILARITY_THRESHOLD` - The default body-similarity percentage (0–100) the [diff engine](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#the-scan-pipeline) uses to decide whether a response matches the success baseline. The per-endpoint threshold is auto-calibrated around this value. Default `90`.
- `TOKEN_GENERATION_LENGTH` - Length of the synthetic/forged token values generated during the tamper tests (and the fallback length for filling form fields). Default `6`. Equivalent to [`--max-chars`](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#character-generation).
- `REFERER_URL` - The `Referer` value used in the baseline [Referer validation check](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#referer-validation-checks-r).
- `ORIGIN_URL` - The `Origin` value used in the [Origin null/absent checks](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#origin-validation-checks-o).
- `EMAIL_VALUE` / `TEXT_VALUE` - Default values used when filling `email` and text-like form fields.
- `INPUT_TYPES_DEFAULTS` - A dictionary mapping HTML input `type`s to the default value used when auto-filling forms.

#### Output & verbosity
- `OUTPUT_DIR` - The directory where the report and PoCs are stored (results are keyed per host). Set by [`-o/--output`](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#specifying-output-directory).
- `JSON_OUTPUT` - When `True`, writes a structured `report.json`. Equivalent to [`--json`](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#json-output).
- `DEBUG` - When `True`, prints requests/responses as they are made. Equivalent to [`--debug`](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#debugging-requests).
- `DEBUG_LEVEL` - The numeric logging level (`25` = PROGRESS, showing phase summaries). Lower values (e.g. via `-v/-vv`) increase verbosity.

#### Browser integration
- `BROWSER_ENABLED` - Enables headless Firefox for the [browser-dependent SameSite tests](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#browser-based-samesite-bypasses-s). Equivalent to [`--browser`](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#browser-integration).
- `AUTO_VALIDATE_POC` - Opens each generated PoC in the browser to confirm it fires. Equivalent to [`--auto-validate-poc`](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#browser-integration).
- `GECKODRIVER_PATH` - Path to the geckodriver binary (defaults to your `PATH`). Equivalent to [`--geckodriver-path`](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#browser-integration).
- `BROWSER_TIMEOUT` - Page-load timeout for the headless browser in seconds. Default `30`. Equivalent to [`--browser-timeout`](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#browser-integration).
- `ENUM_SUBDOMAINS` - Enables crt.sh subdomain enumeration for the `SameSite=Strict` sibling-domain test. Equivalent to [`--enum-subdomains`](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage#browser-integration).

With this knowledge you can fully customise and manipulate XSRFProbe according to your needs and requirements.
