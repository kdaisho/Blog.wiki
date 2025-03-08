### how to copy to clipboard from vim

- select text (V selection)
- "+y

youtube.com/watch?v=dJjQoxwyNCc

1. proxychain configuration file
etc/proxychains4.conf

```sh
sudo service tor start
sudo service tor status
proxychains firefox
```

2. use tor with a proxy for all:

```sh
export ALL_PROXY=socks5://127.0.0.1:9050
```

To check if I'm using tor:

Make sure to start it first.
```sh
sudo service tor start
```

Then
```sh
curl https://ifconfig.me
```

or

```sh
curl --proxy socks5h://127.0.0.1:9050 https://check.torproject.org
```
or even access to my web app. (A server block file has been configured to read real IPs: [How to configure Nginx to read real IP address from who request](https://github.com/kdaisho/Blog/wiki/How-to-configure-Nginx-to-read-real-IP-address-from-who-request))

```sh
curl --proxy socks5h://127.0.0.1:9050 https://brailler.daishodesign.com
```
From within the server, you can read the access log and you'll see completely randomized IP.

```sh
sudo tail -f /var/log/nginx/access.log
```
-------

Web application ethical hacking

https://www.youtube.com/watch?v=X4eRbHgRawI&list=PLdgqgrnMB9RYYYW8bG4HRJQ4ujbURQq-U

3. running juice-shop locally

docs: https://owasp.org/www-project-juice-shop/
repo: https://github.com/juice-shop/juice-shop

there are some peer dependency issue so make sure to install everything you need by adding the flag:

`pnpm install --shamefully-hoist`

4. Sublist3r

- install sublist3r from github
- run
```sh
python sublist3r.py -d irobot.com
# or
# python sublist3r.py -d greyzonewellness.com
```
5. crt.sh
enter:
%.greyzonewellness.com

6. Burpsuite (37:25~)

7. Securityheaders.com (https://securityheaders.com/)

8. Wappalyzer (firefox extension)

9. weleakinfo.com (not available anymore)

10. shodan
https://www.shodan.io/

11. hunter.io
https://hunter.io

```sh
admin@caprevolution.ca
```

OWASP ZAP
https://www.youtube.com/watch?v=QJ5u_dHwoAk&t=336s

12. SQL injection
```sql
' OR 1=1; --
```

--- 
Trying to run ZAP on tor

```sh
proxychains /opt/zaproxy/zap.sh
```
