Hi,<br>this post explains several steps I have done to get `daishodesign.com` up and running on Ubuntu16.04 Nginx web server.
#### 1. Connect via SSH to your server
`ssh root@xxx.xxx.xx.xxx`
#### 2. Create a directory in /var/www/
`sudo mkdir -p /var/www/daishodesign.com/html`
It looks like the last `/html` is additional. You can (I guess) omit it if you don't like it.
#### 3. Reassign ownership of the web directories to my normal user account.
`sudo chown -R $USER:$USER /var/www/daishodesign.com/html`
#### 4. Create server block file called `daishodesign.com` in `/etc/nginx/sites-available/`
Let's make it easy. Copy existing file (Say `example.com` if there is) by typing `cp example.com daishodesign.com` then start edit it as shown below.
````
server {
    listen 80;
    listen [::]:80;

    server_name daishodesign.com www.daishodesign.com;

    root /var/www/daishodesign.com/html;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
        error_page 405 =200 $uri;
    }
}
````