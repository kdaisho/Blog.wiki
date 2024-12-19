### Install Ubuntu from USB

### Install VirtualBox
https://www.youtube.com/watch?v=eor4YCo2K9c&t=69s

(Browser) Download VirtualBox from [Oracle website](https://www.virtualbox.org/)

(Terminal) Go to Download folder, run `sudo dpkg -i {DOWNLOADED_FILE_NAME}.deb`

You'll get error:

```sh
dpkg: dependency problems prevent configuration of virtualbox-{version}
virtualbox-{version} depends on liblzf1 (>= 1.5); however:
  Package liblzf1 is not installed.
virtualbox-{version} depends on libqt{version}help{version} (>= 1.5); however:
  Package libqt{version}help{version} is not installed.
...
```
Install those missing dependency: run
```
sudo add-apt-repository universe
sudo apt update
sudp apt install liblzf1 libqt{version}help{version}
```
Then, if you are prompted to run this, run it.
```sh
sudo apt --fix-broken install
```
Now you can install virtualbox
```sh
sudo dpkg -i {DOWNLOADED_FILE_NAME}.deb
```
### Installing Kali
Go to Kali website

Download from Virtual Machines option, not from Installer Images option

### Set up Kali
Launch VirtualBox

Add Kali if it's not there

Increase memory to 8MB (8192KB)

Click "Start"

If it doesn't, follow the message. You might need to install a few things. Browse the error message, you'll find solutions easily.

#### Kali
```sh
sudo apt update
sudo apt upgrade
```
#### tor
Check proxychains4.conf file to see if `proxy_dns` is not commented in the file.
```sh
vim /etc/proxychains4.conf
```
Installing & running
```sh
sudo apt install tor
sudo service tor start
# check the status to see it's active
sudo service tor status
# run the browser using proxychain
proxychains firefox
```

#### Change Kali password
```sh
passwd
# do it also for superuser too
sudo passwd
```