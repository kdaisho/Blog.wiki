macOS 14 never let me install telnet through brew somehow.

So I ran a container (ubuntu) and did everything in it.


```sh
docker run -it --network host --name my-stuff --rm --privileged ubuntu:bionic
```
Used `host --name` here trying to connect to the host network, but I'm not sure if I needed it.

```sh
apt update -y
```

```sh
apt-get install telnet
```

```sh
telnet 192.168.1.97 8000
```
You need to get the localhost and port from the host.
