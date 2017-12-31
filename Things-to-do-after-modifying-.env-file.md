Here's one thing you make sure to do after making any change on configurations, like .env file for example.

Do
````
php artisan config:clear
````
to clear cache then
````
php artisan config:cache
````
to take advantage of caching on config files to save a couple of milliseconds of loading time. But if there's links using closures, you can't use caching. Links should be using routing. You can check your routing list with this.
````
php artisan route:list
````