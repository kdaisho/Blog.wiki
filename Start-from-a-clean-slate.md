#### Install Ubuntu from USB

#### Install VirtualBox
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
#### Installing Kali
Go to Kali website

Download from Virtual Machines option, not from Installer Images option

#### Set up Kali
Launch VirtualBox

Add Kali if it's not there

Increase memory to 8MB (8192KB)

Click "Start"

If it doesn't, follow the message. You might need to install a few things. Browse the error message, you'll find solutions easily.

```sh
sudo apt update
sudo apt upgrade
```

### Trouble shooting on launching Kali on VirtualBox

When I try to run Kali on VirtualBox I got this error:

> The VirtualBox Linux kernel driver is either not loaded or not set up correctly. Please try setting it up again by executing
`/sbin/vboxconfig` as root.
> If your system has EFI Secure Boot enabled you may also need to sign the kernel modules (vboxdrv, vobxnetflt, vboxnetadp, vboxpci) before you can load them.

I checked BIOS, but Secure Boot was disabled already. (I did it a few months ago)

You can check it without going to BIOS settings.

```sh
mokutil --sb-state
```

After running `sudo /sbin/vboxconfig` and failed, Warp AI recommended install `linux-headers-$(uname -r)`, `gcc`, `make`, `perl`. So I ran this:

```sh
sudo apt-get install -y linux-headers-$(uname -r) gcc make perl
```


The error indicates that the VirtualBox kernel modules are not properly loaded or installed. This is a common issue, especially on systems with Secure Boot enabled. Let's first check if Secure Boot is enabled on the system.

Great news! The VirtualBox kernel modules have been successfully rebuilt and installed. The error has been resolved by:
1. Installing the necessary build tool
2. Rebuilding the VirtualBox kernel modules using vboxconfig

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