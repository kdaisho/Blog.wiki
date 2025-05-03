If you're planning to join a conference such as DEFCON, it's a good idea to enable firewall on your machine. They are disabled by default even for distributed OS such as Athena.

1. Check the status:
```sh
sudo ufw status
```

2. Enable the firewall:
```sh
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable
```

3. Print the detailed status:
```sh
sudo ufw status verbose
```

## What these rules do:
- `deny incoming`: Blocks all unsolicited inbound connections (e.g., port scans, remote shell attempts)
- `allow outgoing`: Allows your device to make outbound connections (e.g., to websites, VPNs, email servers)
