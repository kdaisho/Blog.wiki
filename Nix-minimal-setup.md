https://nixos.org/download/

```sh
sh <(curl -L https://nixos.org/nix/install) --daemon
```

```sh
. /home/jaeger/.nix-profile/etc/profile.d/nix.sh
```
After that, you can start using Nix package manager. Here are some common commands to get you started:

- Search for packages: `nix search nixpkgs packagename`
- Install a package: `nix-env -iA nixpkgs.packagename`
- List installed packages: `nix-env -q`
- Remove a package: `nix-env -e packagename`
- Update all packages: `nix-env -u`