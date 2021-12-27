### How to start PM2 for node app

#### Build application
- `npm run build`
This creates a directory `dist/` and necessary files to run the app. Without this, app won't run.

#### Start PM2 with watch flag
The command for running a node app would be something like this.

```
pm2 start --name <any_name_is_ok> <path_to_starter_script> --watch
```

Example for `daishodesign.com`

```
pm2 start --name daishodesign src/server/server.js --watch
```

After that, you can do other things such as;

List the processes
```
pm2 list
```

Stop a process
```
pm2 stop daishodesign
```

Start a process
```
pm2 start daishodesign
```

Restart a process
```
pm2 restart daishodesign
```

Delete a process
```
pm2 delete daishodesign
```

Delete all processes
```
pm2 delete all
```