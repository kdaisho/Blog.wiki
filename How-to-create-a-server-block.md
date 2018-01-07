Hi, this post explains several steps I did to upload daishodesign.com on Nginx server.
#### 1. Connect via SSH to your server
`ssh root@xxx.xxx.xx.xxx`
#### 2. Create a directory in /var/www/
`sudo mkdir -p /var/www/daishodesign.com/html`
It looks like the last `/html` is additional. You can (I guess) omit it if you don't like it.
#### 3. Reassign ownership of the web directories to my normal user account.
`sudo chown -R $USER:$USER /var/www/daishodesign.com/html`