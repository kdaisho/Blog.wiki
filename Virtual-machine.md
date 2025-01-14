## VM doesn't recognize USB
1. Download VirutalBox Extension Pack from Oracle website
2. Install it
3. On host machine, run to make sure if it's installed
```sh
VBoxManage list extpacks
```
4. Check USB permissions:
- Confirm your user is in the vboxusers group:
```sh
groups $USER
```
5. If vboxusers is missing, add your user:
```sh
sudo usermod -aG vboxusers $USER
```
6. Ensure the USB subsystem is functioning:
```sh
sudo dmesg | grep -i usb
```

```sh
VBoxManage list usbhost
```
```sh
groups $USER
```
```sh
sudo usermod -aG vboxusers $USER
```
Run the command `id`. You should see vboxusers in the list.
```sh
id
```
If you don't see that, you may restart your computer and try id again.

Restarting host machine...

Then `id` prints `vboxusers`.

Go to VirutalBox Manager, Settings > USB

I see a list of devices from USB 2.0 and USB 3.0.