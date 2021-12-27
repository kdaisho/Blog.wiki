### How to run PM2 for node app correctly

#### Build application
- `npm run build`
This creates a directory `dist/` and necessary files to run the app. Without this, app won't run.

#### Start PM2 with watch flag
The command for running a node app would be something like this.

```
pm2 start --name <any_name_is_ok> <path_to_starter_script> --watch
```

Example for `daishodesign.com`
```pm2 start --name daishodesign src/server/server.js --watch`