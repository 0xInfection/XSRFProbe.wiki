```
usage: python3 xsrfprobe.py [-h] [-u URL] [-c COOKIE] [-o OUTPUT] [-d DELAY]
                            [-q] [--user-agent USER_AGENT] [--headers HEADERS]
                            [--exclude EXCLUDE] [--timeout TIMEOUT]
                            [--max-chars MAXCHARS] [--skip-analysis]
                            [--update] [--random-agent] [--version]
Required Arguments:
  -u URL, --url URL     Main URL to test

Optional Arguments:
  -c COOKIE, --cookie COOKIE
                        Cookie value to be requested with each successive
                        request. If there are multiple cookies, separate them
                        with commas. For example: `-c PHPSESSID=i837c5n83u4,
                        _gid=jdhfbuysf`.
  -d DELAY, --delay DELAY
                        Time delay between requests in seconds. Default is
                        zero.
  --headers HEADERS     Comma separated list of custom headers you'd want to
                        use. For example: ``--headers Accept=text/php,
                        DNT=1``.
  -q, --quiet           Set the DEBUG mode to quiet. Report only when
                        vulnerabilities are found. Minimal output will be
                        printed on screen.
  --user-agent USER_AGENT
                        Custom user-agent to be used. Only one user-agent can
                        be specified.
  --exclude EXCLUDE     Comma separated list of paths or directories to be
                        excluded which are not in scope. These paths/dirs
                        won't be scanned. For example: `--exclude somepage/,
                        sensitive-dir/, pleasedontscan/`
  --timeout TIMEOUT     HTTP request timeout value in seconds. The entered
                        value must be in floating point decimal. Example:
                        ``--timeout 10.0``
  --max-chars MAXCHARS  Maximum allowed character length for the custom token
                        value to be generated. For example: `--max-chars 5`.
                        Default value is 6.
  --skip-analysis       Skip the Post-Scan Analysis of Tokens which were
                        gathered during requests
  --update              Update XSRFProbe to latest version on GitHub via git.
  --random-agent        Use random user-agents for making requests
  --version             Display the version of XSRFProbe and exit.
```
### Main Domain
Option: `-u` or `--url`

The main URL of the site you want to scan.
```
python xsrfprobe.py -u http://example.com
```
> __NOTE:__
> XSRFProbe has a well efficient built-in crawler, so only the site's domain will work. 

### Adding Cookies
Option: `-c` or `--cookies`

This option helps you to supply a comma separated list of external custom cookies which will be used during all requests. See [advanced usage](https://github.com/0xinfection/xsrfprobe/wiki/Advanced-Usage) for more info on why you should use cookies.
```
python3 xsrfprobe.py -u http://example.com -c "PHPSESSID=i837c5n83u4, _gid=jdhfbuysf"
```
### Custom User-Agent
Option: `--user-agent`

This option (`--user-agent`) enables you to supply custom user-agent value. For example, if you want XSRFProbe to make requests as Googlebot crawler, you might use:
```
python xsrfprobe.py -u http://example.com --user-agent "Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)"
```
### Request Timeout
Option: `--timeout` | Default: `7`

It is possible to specify a number of seconds to wait before considering the HTTP(S) request timed out. The valid value is an `int`, for instance if you want to set the timeout value to 10 seconds, you might use
```
python xsrfprobe.py -u http://example.com --timeout 10
```
### Request Delay
Option: `-d` or `--delay` | Default: `0`

By using this option, it is possible to specify a number of seconds to hold between each HTTP(S) request. The valid value is an `int`, for instance if you want to set the delay value to 2 seconds, you might use:
```
python xsrfprobe.py -u "http://example.com" -d 2
```
### Custom HTTP Headers
Option: `--headers`

This option enables you to supply a comma separated list of custom headers which you might want XSRFProbe to use during all requests.
```
python xsrfprobe.py -u http://example.com --headers "Accept=text/php, DNT=1"
```
> __NOTE:__
> The additional headers which you'll supply will be appended to a list of default headers. For more info on controlling headers, see [advanced usage](https://github.com/0xinfection/xsrfprobe/wiki/Advanced-Usage/).

### Using Random User-Agents
Option: `--random-agent` 

This option enables you to make requests using random user-agents for different requests.
```
python xsrfprobe.py -u http://example.com --random-agent
```
> __NOTE:__
> Using this argument is not recommended. For more info on when you should and why you shouldn't use,  see [advanced usage](https://github.com/0xinfection/xsrfprobe/wiki/Advanced-Usage/).

### Character Generation
Option: `--max-chars` | Default: `6`

This option enables you to supply the length of form submission string values which you might want XSRFProbe to submit whenever a form is found.
```
python xsrfprobe.py -u http://example.com --headers "Accept=text/php, DNT=1"
```
> __NOTE:__
> The additional headers which you'll supply will be appended to a list of default headers. For more info on controlling headers, see [advanced usage](https://github.com/0xinfection/xsrfprobe/wiki/Advanced-Usage/).

### Excluding Directories
Option: `--exclude`

This option enables you to supply a comma separated list of directories which are out of scope and will not be scanned. See [advanced usage](https://github.com/0xinfection/xsrfprobe/wiki/Advanced-Usage) for more info.

```
python3 xsrfprobe.py -u http://example.com --exclude "sensitive_dir/, dontscanme/"
```

### Controlling Verbosity
Option: `-q` or `--quiet`

It is possible to control XSRFProbe's verbose output using `-q/--quiet` option as follows:
```
python xsrfprobe.py -u http://example.com --quiet
```
> __NOTE:__
> Using this option significantly decreases the output, and xsrfprobe will only report to the terminal only if some significant vulnerability is found. You will also not know what going on under the hood. This option is turned `off` by default, so you'll have to explicitly set this option for a quiet output.

### Skip Post-Scan Analysis
Option: `--skip-analysis`

This option enables you to skip the post-scan analysis of tokens which were gathered during various requests.
```
python xsrfprobe.py -u http://example.com --skip-analysis
```
### Updating XSRFProbe
Option: `--update`

If this option is enabled, XSRFProbe will check for updates. If a newer version will available, XSRFProbe will download and merge the updates into the current directory.
```
python xsrfprobe.py --update
```
### XSRFProbe Version
Option: `--version`

This option displays the current version of XSRFProbe which you're using.
```
python xsrfprobe.py --update
```