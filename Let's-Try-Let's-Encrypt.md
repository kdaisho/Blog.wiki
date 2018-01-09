If you get this
````
gpg: keyring `/tmp/tmptwv64yji/secring.gpg' created
gpg: keyring `/tmp/tmptwv64yji/pubring.gpg' created
gpg: requesting key XXXXXXX from hkp server keyserver.ubuntu.com
gpgkeys: key YOURKEY can't be retrieved
gpg: no valid OpenPGP data found.
gpg: Total number processed: 0
gpg: keyserver communications error: keyserver helper general error
gpg: keyserver communications error: unknown pubkey algorithm
gpg: keyserver receive failed: unknown pubkey algorithm
Failed to add key.
````
I Tried this
````
sudo apt-key adv --recv-key --keyserver keyserver.ubuntu.com YOURKEY
````
And it worked!
So I continued
`sudo apt-get update`
Then
`sudo apt-get install python-certbot-nginx`
It will uses **29.4 MB** of disk space. You'll get prompt to continue. Hit [Y]

#### Check firewall status
`sudo ufw status` It returned
`Status: inactive` again
`sudo ufw status verbose`
`Status: inactive` :(
So I tried
`sudo apt-get install ufw`
Maybe it was not needed at all because status was still inactive after the installation.

#### Trying to kick the firewall
`sudo ufw enable` So it asked
`Command may disrupt existing ssh connections. Proceed with operation (y|n)?`
Yeah right enabling firewall could have myself being kicked out of connection but hit [y]
Then I tried again
`sudo ufw status`
`Status: active` :)
So I added
`sudo ufw allow 'Nginx Full'` it returned
````
Rule added
Rule added (v6)
````
I added to delete regular HTTP as I won't need it anymore. I have `Full` now.
`sudo ufw delete allow 'Nginx HTTP'`
It returned
````
Could not delete non-existent rule
Could not delete non-existent rule (v6)
````


IMPORTANT NOTES:
 - Congratulations! Your certificate and chain have been saved at:
   /etc/letsencrypt/live/mybrailler.com/fullchain.pem
   Your key file has been saved at:
   /etc/letsencrypt/live/mybrailler.com/privkey.pem
   Your cert will expire on 2018-04-09. To obtain a new or tweaked
   version of this certificate in the future, simply run certbot again
   with the "certonly" option. To non-interactively renew *all* of
   your certificates, run "certbot renew"
 - Your account credentials have been saved in your Certbot
   configuration directory at /etc/letsencrypt. You should make a
   secure backup of this folder now. This configuration directory will
   also contain certificates and private keys obtained by Certbot so
   making regular backups of this folder is ideal.
 - If you like Certbot, please consider supporting our work by:
````
I tried to check ufw status
`sudo ufw status`
It returned
`Status: inactive`
