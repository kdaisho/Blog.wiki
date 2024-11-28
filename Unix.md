* [sed](https://github.com/kdaisho/Blog/wiki/sed)
* [Unix Command Cheatsheet](https://github.com/kdaisho/Blog/wiki/Unix-Command-Cheatsheet)

## List in 1 column

```sh
ls -1

# output
README.md
apps
docker-compose.yml
node_modules
package.json
...
```


## Backticks, Parenthesis

```sh
echo `date`

# output
Wed Nov 27 21:04:41 EST 2024

echo $(date)

# output
Wed Nov 27 21:04:41 EST 2024

echo some long data > blah-`date +%F`.log # or blah-$(date +%F).log

# creates a file with the content
blah-2024-11-27.log
```