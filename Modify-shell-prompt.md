You might want to display the current shell environment in shell prompt (nix-shell):

```
(nix-shell) username@username-laptop:~$
```

Add this to your `.bashrc` or `.zshrc` file.

```.bashrc
# Check if we are in a Nix environment
if [[ -n "$IN_NIX_SHELL" ]]; then
    export PS1="(nix) $PS1"
else
    nix-shell
fi
```