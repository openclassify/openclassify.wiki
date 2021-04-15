You must use php 7.3 or above (Not tested with PHP 8 but it should work)

`git stash save 15.01`

`git pull origin master`

Update your composer.json. Pull new version or paste all files and overwrite. 


`rm -rf vendor`

`rm -f composer.lock`

`rm -rf core`


We do not use core folder anymore

`php74  -d memory_limit=-1  /usr/local/bin/composer.phar  install`

`rm -f bootstrap/cache/*`

`php74 artisan addon:reinstall dashboard`

`php74 artisan migrate --all-addons`

Create `category_icon` folder from files module