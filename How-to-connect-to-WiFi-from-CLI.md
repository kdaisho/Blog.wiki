```sh
sudo systemctl restart NetworkManager
```

```sh
nmcli device wifi list       # scan for networks
nmcli device wifi connect "SSID" password "YOUR_PASSWORD"
```
_SSID: Service Set IDentifier_
