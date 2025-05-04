## First thing to do after installation - X1 Carbon 7th Gen

If you picked GNOME for the desktop environment, you must've noticed - lock-screen, sleep-on-lid-close were not functioning.

This is because Athena comes with a desktop manager - SDDM which is designed for KDE Plasma.

Replacing SDDM with GDM fixes everything.

### Steps

1. Print current desktop manager:
```sh
echo $XDG_CURRENT_DESKTOP
```

2. Install GDM:
```sh
sudo pacman -S gdm
```

3. Disable SDDM:
```sh
sudo systemctl disable sddm
```
Note: running this kills GUI entirely.

4. Enable GDM:
```sh
sudo systemctl enable gdm
```

5. Reboot:
```sh
reboot
```

GDM will now handle your sessions corrctly, and the lock screen should work. You can even use <Super> key for creating shortcut keys.

## Second thing to do - fix shortcuts

### Lock Screen
Replace the command with `loginctl lock-session` - this is for GNOME.

### Terminal
Replace the command with `alacritty` if you chose it over kitty.
