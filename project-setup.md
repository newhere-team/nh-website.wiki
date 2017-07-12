this web project is developed using **php/laravel** with a **postgres database** for the backend and **angular js (1)** for the frontend. package and build management used are composer for the backend and bower for the frontend as well as gulp/elixir for asset management. composer requires a working php environment. bower and gulp require nodejs with npm.

Installation
======
the laravel backend framework provides a vagrant box ([Homestead](https://laravel.com/docs/master/homestead)) that provides the required software for this project. software frameworks and libraries must installed regardless. 

required software:
* web server (e.g. Nginx)
* php 5+ interpreter
* postgres database
* node js

docker installation
------
as an alternative to installing the required software and frameworks locally you can leverage a mounted docker container to install the project and run the server using the provided _docker-composer.yml_ and _.env.sample_. this process also starts the server.

1. rename the _.env.sample_ file to _.env_
2. replace arguments enclosed in brackets ([Github Access Token](https://github.com/settings/tokens/new))
3. execute the following powershell commands in the project directory

```powershell
docker-compose up -d

$con = ("" + (docker ps | sls laravel)).Substring(0,6)
docker exec -it $con bash

composer update --no-scripts
composer install
npm install -g gulp bower
npm install && bower install --allow-root

php artisan migrate --force
gulp
```

required framework/libraries
------
regardless how you run the required software, you need to install project specific framework and library dependencies. package handler and task runner are available for this setup process. (see command-line help below)

important frameworks/libraries: Laravel, Angular JS, Angular JS Material, Leaflet JS  
build tools: composer, bower, gulp, npm

### backend
```shell
composer update --no-scripts
composer install
```

### frontend
```shell
npm install -g gulp bower
npm install
bower install
```

### publishing
```shell
gulp
php artisan migrate --force
```

Troubleshooting
======
* `Whoops, looks like something went wrong.`  
    - change/add 'APP_DEBUG' in .env file to 'true' 

* `An error occurred while removing the VCS metadata: Could not delete [...].git/ [...]`    
    - file might be locked (e.g. tortoise git cache process); composer installation is still successful

* `production.ERROR: RuntimeException: Unable to boot ApiServiceProvider, configure an API domain or prefix. in /var/www/html/[...]/DingoServiceProvider.php`    
    - change/add 'API_PREFIX' in .env file to 'api'

* `production.ERROR: RuntimeException: No supported encrypter found. The cipher and / or key length are invalid. in /var/www/html/[...]/EncryptionServiceProvider.php`  
    - change/add 'APP_KEY' in .env file to a random, 32 character string (and restart server)

* `notify-send must be installed on the system.`  
    - npm install gulp-notify; the gulp process should have been successful regardless of this error

* `possibly unhandled rejection: {"data":{"message":"SQLSTATE[42P01]: Undefined table: 7 ERROR:  relation \"languages\" does not exist [...]`  
    - server started without database migration  
         execute php artisan migrate --force