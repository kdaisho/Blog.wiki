### List Active Localhost Port
`sudo lsof -i -P -n | grep LISTEN`
###  Kill a Process Running on Particular Port (e.g. 8080)
`kill -9 $(sudo lsof -t -i:8080)`

### Grep
`grep -ir "console" .`

(-i = case insensitive, -r = search recursively)

`zgrep FILE`

(search inside gzip file)

### Find running node process
`ps aux | grep node`

(a = show processes for all users, u = display the process's user/owner, x = also show processes not attached to a terminal)