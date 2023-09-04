_Sep 4, 2023_

I created `fem` subdomain on `daishodesign.com`. (`https://fem.daishodesign.com`)

Here are the steps I took.

## Create a record with the domain registerer (cloudflare)

1. Log in to Cloudflare
2. Select `daishodesign.com`
3. Click `+ Add record`
4. Select `A` for type
5. Enter `fem` to Name field
6. Enter the IP address for `daishodesign` (192.18.153.207) to IPv4 address field
7. Click Save

_Creating A record might take some time to propagate, but it should be a few minutes according to most of my cases._

## Create a server block configuration (nginx)

1. Log in to the server
2. Navigate to `/etc/nginx/sites-available`. There should be `daishodesign.com` file.
3. Create a server block file for `fem.daishodesign.com`

```sh
sudo vim fem.daishodesign.com
```

4. Add below to the file

```sh
server {
    listen 80;
    # listen [::]:80;

    root /var/www/fem.daishodesign;
    index index.html;

    server_name fem.daishodesign.com;

    location / {
        # Your additional configation for the website goes here.
    }
}
```

_Two pieces of code: `listen [::]:80;` and `location / {...` may not be necessary. they are commented out as in the example above, but the subdomain works perfectly without them._

_Don't add another server block to `daishodesign.com` file as I did for `brailler.daishodesign.com` subdomain. It is working, but the server block should be defined in a separate file. Every time I run `sudo nginx -t`, I get a weird warning, and we want to avoid this._

```sh
nginx: [warn] conflicting server name "" on 0.0.0.0:80, ignored
```

6. Create a symlink for `fem.daishodesign.com` to `sites-enabled`

```sh
sudo ln -s /etc/nginx/sites-available/fem.daishodesign.com /etc/nginx/sites-enabled/fem.daishodesign.com
```

7. It's almost done. Run a test to validate the syntax.

```sh
sudo nginx -t
```

8. Restart nginx

```sh
sudo systemctl restart nginx
```

## Add an index.html to the directory (nginx)

1. Go to `/var/www/`
2. Create a folder and name it `fem.daishodesign`
3. Add a simple HTML file to test
```html
<h1>Hi, it's fem</h1>
```
4. Visit the domain (`https://fem.daishodesign.com`)
