If you want to run Gobuster with **proxychains**, appending `proxychains gobuster ...` like you would with **mitmproxy** won't work. Your real IP will still be exposed.

### Steps to run Gobuster through Tor:

1. First, make sure **Tor** is running:

```sh
sudo systemctl start tor
```

2. Now, you can run Gobuster with the following command, using the --proxy option to route traffic through the Tor network (via SOCKS5)

```sh
gobuster dir --proxy socks5://127.0.0.1:9050 -u https://daishodesign.com -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
```
