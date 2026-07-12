## Understanding how XSRFProbe Works
XSRFProbe does not declare an endpoint vulnerable on a single heuristic. For every form it finds, it first learns what a *successful* submission looks like, then replays that submission under a series of tampered conditions and watches whether the server still accepts it. Each condition maps to a known CSRF defence (or a known way to bypass one) and carries a stable test ID, a severity, and — where relevant — an exploitability precondition.

This page walks through the scan pipeline and then catalogs every test the engine performs.

### The Scan Pipeline
Module: [`handler.py`](https://github.com/0xInfection/XSRFProbe/blob/master/xsrfprobe/core/handler.py)

For each discovered form, the engine runs the following stages in order:

1. __Form Discovery.__ Every form on the page is parsed ([`Parser.py`](https://github.com/0xInfection/XSRFProbe/blob/master/xsrfprobe/modules/Parser.py)). Its action, method and enctype are resolved, and its inputs are filled with sensible defaults so it can actually be submitted.
2. __Benchmarking.__ The form is submitted three times with freshly fetched token/session pairs to build a *baseline of success*. The diff engine strips volatile content (numbers, long hex strings, scripts), intersects the tokens common to all three responses, and auto-calibrates a per-endpoint similarity threshold. This baseline is what every later probe is compared against.
3. __Forged-Token Probe.__ The form is submitted once more with a *corrupted* anti-CSRF token but a valid session. If the response diverges from the baseline, the server genuinely validates the token; if it still matches, the token is not enforced. This is a far more reliable discriminator than comparing against a plain page load.
4. __Discriminativeness Gate.__ A plain GET is also sent. If both a forged token *and* a plain GET match the success baseline, a real submission cannot be told apart from a page load, so the response is *non-discriminative* and the body-diff bypass tests are skipped to avoid false positives.
5. __Test Execution.__ The token, header, cookie, encoding and (optionally) browser tests below are run.
6. __Proof of Concept.__ For every proven bypass, a tailored PoC is generated.
7. __Post-Scan Analysis.__ Once all endpoints are scanned, every token gathered across the run is analysed for predictability.

> The diff engine ([`diff.py`](https://github.com/0xInfection/XSRFProbe/blob/master/xsrfprobe/core/diff.py)) is status-code aware and self-calibrating: near-static pages get a strict match cutoff, dynamic pages a looser one, instead of a single global magic number.

### Test Catalog
Each test emits a finding keyed by a stable ID. Findings are graded by [severity and exploitability](https://github.com/0xInfection/XSRFProbe/wiki/XSRFProbe-Internals#severity-and-exploitability).

#### __Token Presence Checks (`D`)__
Module: [`handler.py`](https://github.com/0xInfection/XSRFProbe/blob/master/xsrfprobe/core/handler.py), [`Token.py`](https://github.com/0xInfection/XSRFProbe/blob/master/xsrfprobe/modules/Token.py)

Anti-CSRF tokens are detected across the submitted parameters, the request body/query, response headers and cookies, using a curated list of [known token names](https://github.com/0xInfection/XSRFProbe/blob/master/xsrfprobe/files/paramlist.py) plus value heuristics (length, character variety) to avoid mislabelling flags or short IDs.
- __D1__ — No anti-CSRF token present anywhere. The endpoint is directly forgeable.
- __D2__ — A *login* form (username/email + password) with no token, i.e. login CSRF: an attacker can force a victim to authenticate into an attacker-controlled account.

#### __Token Tampering Tests (`T`)__
Module: [`Token.py`](https://github.com/0xInfection/XSRFProbe/blob/master/xsrfprobe/modules/Token.py)

Run only when a token is present *and* the benchmark is discriminative. Each test tampers with exactly one variable and checks whether the submission still succeeds.
- __T2__ — Validation depends on the HTTP method. The request is replayed with `GET`↔`POST` switched.
- __T3__ — The token parameter (and any matching double-submit cookie) is removed entirely.
- __T4__ — The token is not tied to the session: a token minted in a fresh, unauthenticated session is replayed with the victim's session.
- __T5__ — The token is tied to a *non-session* cookie (e.g. `csrfKey`) rather than the session; a self-issued token+cookie pair is replayed.
- __T6__ — Naive double-submit cookie: the server only checks that the body token equals the cookie token, with no session/crypto binding. Both are set to an attacker-chosen value.
- __T7__ — The token parameter is present but empty.
- __T8__ — A token carried in a custom request header can be omitted or replaced with an arbitrary value.

#### __Method Override & Content-Type Bypasses (`M`)__
Module: [`Token.py`](https://github.com/0xInfection/XSRFProbe/blob/master/xsrfprobe/modules/Token.py), [`handler.py`](https://github.com/0xInfection/XSRFProbe/blob/master/xsrfprobe/core/handler.py)
- __M1__ — A `GET` request carrying `_method=POST` is honoured as a state-changing POST while skipping token validation.
- __M2__ — An `X-HTTP-Method-Override` (or similar) header downgrades the method. Only flagged when CORS actually permits a credentialed cross-site request carrying that header — otherwise it is server-side only and not browser-exploitable.
- __M4__ — The form is accepted, *without* a token, under an alternate `Content-Type` (`text/plain`, `application/json`).

#### __Origin Validation Checks (`O`)__
Module: [`Origin.py`](https://github.com/0xInfection/XSRFProbe/blob/master/xsrfprobe/modules/Origin.py)

Tests whether `Origin`-header validation can be defeated.
- __O1__ — Server accepts `Origin: null` (produced by sandboxed iframes, `file://`, and cross-origin redirects).
- __O2__ — Server accepts a spoofed subdomain origin (`https://target.com.evil-attacker.com`), defeating naive "starts-with"/regex checks.
- __O3__ — Server accepts the request with the `Origin` header omitted entirely.

#### __Referer Validation Checks (`R`)__
Module: [`Referer.py`](https://github.com/0xInfection/XSRFProbe/blob/master/xsrfprobe/modules/Referer.py)

Tests whether `Referer`-header validation is present and defeatable.
- __R0__ — The `Referer` header is not validated at all (a weak control on its own).
- __R1__ — Validation depends on the header being present; omitting `Referer` (and `Origin`) is accepted.
- __R2a__ — Regex bypass with the target as a subdomain of the attacker (`https://target.com.evil-attacker.com/csrf`).
- __R2b__ — Regex bypass with the target in the query string (`http://evil-attacker.com/csrf?target.com`, paired with `Referrer-Policy: unsafe-url`).
- __R2c__ — Regex bypass with the target in the path (`http://evil-attacker.com/target.com/csrf`).

> Referer/Origin tests are skipped when a token is confirmed to be enforced, since a bypass request would still carry a valid token and produce a false positive. This can be overridden (for research) with [`--force-header-tests`](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage).

#### __Cookie & SameSite Checks (`C`)__
Module: [`Cookie.py`](https://github.com/0xInfection/XSRFProbe/blob/master/xsrfprobe/modules/Cookie.py)

`Set-Cookie` lines are parsed with the standard-library cookie parser (robust to folded headers and quoting) and each cookie's `SameSite` posture is assessed.
- __C1__ — A cookie's `SameSite` attribute is weak: `None` (no protection), `None` without `Secure` (rejected by modern browsers), or absent (relies on the browser's Lax-by-default, not enforced on legacy clients). `Lax`/`Strict` are recorded as strengths.
- __C2__ — No cookie on the endpoint carries a `SameSite` attribute at all.

#### __Token Encoding Detection (`E`)__
Module: [`Encoding.py`](https://github.com/0xInfection/XSRFProbe/blob/master/xsrfprobe/modules/Encoding.py)
- __E1__ — The token matches a structured hash format (with salts/prefixes) suggesting predictable generation. Bare hex/base64 strings that could be strong random tokens are deliberately *not* flagged, keeping this signal low-noise.

#### __Browser-Based SameSite Bypasses (`S`)__
Module: [`Browser.py`](https://github.com/0xInfection/XSRFProbe/blob/master/xsrfprobe/modules/Browser.py)

Only run with [`--browser`](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage) (headless Firefox), where a real browser is needed to exercise the bypass.
- __S2__ — `SameSite=Strict` bypassed via a client-side/open-redirect gadget on the target origin.
- __S3__ — `SameSite=Strict` bypassed via reflected XSS on a sibling subdomain (subdomains enumerated via crt.sh; requires `--enum-subdomains`).
- __S4__ — `SameSite=Lax` bypassed via cookie refresh: cookies lack an explicit `SameSite` and an OAuth/SSO refresh flow is present, opening a short cross-site POST window.

#### __Post-Scan Token Analysis (`A`)__
Module: [`Analysis.py`](https://github.com/0xInfection/XSRFProbe/blob/master/xsrfprobe/modules/Analysis.py)

After scanning, tokens grouped by field name (with ≥2 distinct samples) are analysed for predictability using Shannon [entropy](http://en.wikipedia.org/wiki/Entropy_%28information_theory%29), the normalised [Levenshtein](https://en.wikipedia.org/wiki/Levenshtein_distance) edit distance between samples, and the shared static prefix.
- __A1__ — The token field looks forgeable: low inter-token variance (min normalised edit distance below `0.5`) or a small dynamic component (~6 chars or fewer, brute-forceable). Otherwise it is recorded as a strength.

### Severity and Exploitability
Module: [`severity.py`](https://github.com/0xInfection/XSRFProbe/blob/master/xsrfprobe/files/severity.py)

Every test ID maps to a severity and, where the attack needs more than a victim visiting an attacker page, an explicit precondition note.

| Severity | Tests | Meaning |
| --- | --- | --- |
| __HIGH__ | `D1`, `T2`, `T3`, `T4`, `T7`, `T8`, `M1`, `M2`, `M4`, `A1` | Missing or broken token defence — directly forgeable. |
| __MEDIUM__ | `D2`, `T5`, `T6`, `O1`, `O2`, `O3`, `R1`, `R2a`, `R2b`, `R2c`, `E1`, `S2`, `S3`, `S4` | Exploitable only under an additional precondition or a weaker control. |
| __LOW__ | `R0`, `C1`, `C2` | Weak control or hygiene issue. |

Notable preconditions surfaced in reports:
- __`T5`, `T6`__ require the attacker to be able to *write* the CSRF cookie (subdomain cookie-tossing, a cookie-injection gadget, or an HTTP MITM).
- __`M2`__ requires permissive CORS that lets the custom header ride a credentialed cross-site request.
- __`R0`–`R2c`__ are only meaningful where Referer validation is the *sole* CSRF defence.
- __`D1`, `D2`, `C2`__ carry the reminder that browsers default cookies to `SameSite=Lax`, which already blocks most cross-site POSTs.

### Proof of Concept Generation
Module: [`Generator.py`](https://github.com/0xInfection/XSRFProbe/blob/master/xsrfprobe/modules/Generator.py)

When a bypass is proven, PoCs are generated *scoped to the form's method, enctype and the specific bypass* — not a single generic form. Depending on the finding this includes auto-submitting POST forms, hidden-`<img>`/link GET payloads, `iframe` and `XHR`/`fetch` variants, method-override and `Content-Type` bypass payloads, double-submit cookie forgeries, and Referer-suppressed submissions. With [`--browser --auto-validate-poc`](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage) each PoC is opened in headless Firefox and re-checked against the success baseline to confirm it actually fires.

PoC generation can be disabled with [`--skip-poc`](https://github.com/0xInfection/XSRFProbe/wiki/General-Usage).

The source is heavily documented; browse the [source code](https://github.com/0xInfection/XSRFProbe) for the finer details of each check.
