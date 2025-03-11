## FFUF

FFUF (Fuzz Faster U Fool) is a fast and flexible web fuzzing tool used for discovering hidden files, directories, and parameters on a website.

Usage example:
```sh
ffuf -u https://brailler.daishodesign.com -w /usr/share/wordlists/dirb/common.txt -x socks5://127.0.0.1:9050 -e .php,.txt,.html
```
_-u: Target URL_

_-w: Wordlist file path and (optional) keyword separated by colon. eg. '/path/to/wordlists:KEYWORD'_

_-x: (optional) Proxy URL (SOCKS5 or HTTP)_

_-e: (optional) Comma separated list of extensions_

### What happens if you don’t use -e?
FFUF will only test the exact words in your wordlist without adding extensions.
Example without -e:

```sh
ffuf -u http://target.com/FUZZ -w wordlist.txt
```

```sh
http://target.com/admin
http://target.com/login
http://target.com/index
```

### What happens if you use -e?
FFUF appends each extension to every word in your wordlist.
Example with -e .php,.html,.txt:

```sh
ffuf -u http://target.com/FUZZ -w wordlist.txt -e .php,.html,.txt
```

```sh
http://target.com/admin
http://target.com/admin.php
http://target.com/admin.html
http://target.com/admin.txt
http://target.com/login
http://target.com/login.php
http://target.com/login.html
http://target.com/login.txt
```

