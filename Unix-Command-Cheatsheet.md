### List Active Localhost Port
`sudo lsof -i -P -n | grep LISTEN`
### Kill a Process Running on Particular Port
Port 8080 for example: `kill -9 $(sudo lsof -t -i:8080)`