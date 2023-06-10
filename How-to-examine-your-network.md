Imagine the application you're using is down. You want to know if it's the app or the network.

Step 1 - ping
```
ping google.com
```
No response. Then the next.

Step 2 - traceroute
`traceroute` prints all hops from your computer to the destination.

```
traceroute google.com
```

Step 3 - netstat
`netstat` displays active network connections and listening ports on a system.
```
netstat -lt | less
```
__-l__ - prints full IPv6 address 

__-t__ - filters for TCP connections

__less__ - displays pages one at a time