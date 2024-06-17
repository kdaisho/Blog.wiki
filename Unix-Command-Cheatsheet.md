### List all files
```sh
find ./
```

### Count number of files under the current directory
```sh
find ./ -type f | wc -l
```

### Count number of directories under the current directory
```sh
find ./ -type d | wc -l
```

### List active ports
`lsof -i -P -n | grep LISTEN`

**_-i_** = internet files or sockets

### Print processes on port 3000
`lsof -i tcp:3000`

**_-i_** = internet files or sockets

###  Kill a process running on a particular port (e.g., 8080)
`kill -9 $(sudo lsof -t -i:8080)`

### Grep
`grep -ir "console" .`

**_-i_** = case insensitive\
**_-r_** = search recursively)\

`zgrep FILE`

(search inside gzip file)

### Find running node process
`ps aux | grep node`

(a = show processes for all users, u = display the process's user/owner, x = also show processes not attached to a terminal)