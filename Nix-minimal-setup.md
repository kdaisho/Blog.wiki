https://nixos.org/download/

### Download & installation
```sh
sh <(curl -L https://nixos.org/nix/install) --daemon
```

After successful installation, run nix.

### On Ubuntu
```sh
. /home/jaeger/.nix-profile/etc/profile.d/nix.sh
```
### On Kali
```sh
. /etc/profile.d/nix.sh
```

### On Ubuntu
When you run `nix-env -q` on Ubuntu, you'll see nix along with other installed packages (after installing nodejs and deno)
```sh
deno-2.1.9
nix-2.26t.2
nodejs-22.13.1
```

### On Kali
But on Kali, you don't see nix in the list. This is actually normal behavior. It's because nix itself is not installed via `nix-env`. Instead, nix is installed system-wide through the installation script, typically in `/nix/store` with its binaries linked in system locations. 
```sh
deno-2.1.9
nodejs-22.13.1
```
You can verify your nix installation by running:
```sh
nix --version
```
This will show you the version of nix that's currently installed on your system, even though it doesn't appear in thee `nix-env -q` output.


Here are some common commands to get you started:

- Search for packages: `nix search nixpkgs packagename`
- Install a package: `nix-env -iA nixpkgs.packagename`
- List installed packages: `nix-env -q`
- Remove a package: `nix-env -e packagename`
- Update all packages: `nix-env -u`