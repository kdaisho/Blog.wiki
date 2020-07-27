### How to run PM2 for node app correctly
- Start PM2 with watch flag
 - `pm2 start --name <any_name_is_ok> <path_to_starter_script> --watch`
 - This is for my portfolio, for example `pm2 start --name daishodesign src/server/server.js --watch`