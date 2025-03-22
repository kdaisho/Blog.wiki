## Nginx server

For system login attempts (SSH, etc.), check **auth.log**:

e.g.,
```sh
/var/log/auth.log
```

For requests to your web apps, check **access.log** which primarily logs HTTP requests:

```sh
/var/log/nginx/access.log
```

Use tail with -f option when you observe:
```sh
tail -f /var/log/nginx/access.log
```
*`-f`: follow*

## Nginx does not log by default (access.log)
Nginx does not log requests unless it is explicitly configured to do so.

### Example of standard access log configuration:

In most Nginx configurations, an access_log directive looks something like this:

Example:
```sh
server {
    listen 80;
    server_name example.com;

    access_log /var/log/nginx/access.log;

    location / {
        # Your usual server block settings
    }
}
```

This would log all requests to `example.com` into `/var/log/nginx/access.log`.

My case:
```sh
server {
    listen 80;
    server_name brailler.daishodesign.com;

    location / {
        # Your usual server block settings
        access_log /var/log/nginx/access.log combined;
    }
}
```
I added the line in `location` block with `combined` keyword. This enabled logging requests not only for `brailler.daishodesign.com` but also `daishodesign.com`.

Details: [How to configure Nginx to read real IP address from who request](https://github.com/kdaisho/Blog/wiki/How-to-configure-Nginx-to-read-real-IP-address-from-who-request)

