this web project is developed using **php/laravel** with a **postgres database** for the backend and **angular js (1)** for the frontend. package and build management used are composer for the backend and bower for the frontend as well as gulp/elixir for asset management. composer requires a working php environment. bower and gulp require nodejs with npm.

Installation
======
the laravel backend framework provides a vagrant box ([Homestead](https://laravel.com/docs/master/homestead)) that provides the required software for this project. software frameworks and libraries must installed regardless. 

required software:
* web server (e.g. Nginx)
* php 5+ interpreter
* postgres database
* node js

docker server
------
as an alternative to installing the required software and frameworks locally you can leverage a mounted docker container to install the project and run the server using the provided _docker-composer.yml_ and _.env.sample_. this process also starts the server.

1. rename the _.env.sample_ file to _.env_
2. replace arguments enclosed in brackets ([Github Access Token](https://github.com/settings/tokens/new))
3. execute the following powershell commands in the project directory

```powershell
docker-compose up -d

$con = ("" + (docker ps | sls laravel)).Substring(0,6)
docker exec -it $con bash
```
4. install required frameworks/libraries through the docker container

required frameworks/libraries
------
regardless how you run the required software, you need to install project specific framework and library dependencies. package handler and task runner are available for this setup process. (see command-line help below)

important frameworks/libraries: Laravel, Angular JS, Angular JS Material, Leaflet JS  
build tools: composer, bower, gulp, npm

```shell
composer update --no-scripts
composer install
npm install -g gulp bower
npm install && bower install --allow-root

php artisan migrate --force
php artisan db:seed --force
gulp
```

Debugging
======
javascript, css and assets are transformed by the provided build scripts. gulp must build the project for changes to have effect. sourcemaps are generated when possible.

project structure:
* angular - frontend javascript, newhere specific
* app - backend php, laravel framework, newhere specific
* config - backend php, laravel framework, startup related
* database - backend postgres, newhere specific
* storage - containing server logs, cache, etc.
* public - webserver root directory

backend: php
------
the provided dockerfile will install and configure xdebug to the php container when built. you need to set both host and idekey in your _.env_ file for xdebug. default values can be inspected in the provided dockerfile. default xdebug port is 9000.

>>>
PHP_XDEBUG_ENABLED=1  
XDEBUG_CONFIG="idekey=PHPSTORM remote_host=192.168.1.100"
>>>

_remote_host_ is the network address of your local machine you want to debug on. _idekey_ is a sessionkey sent through the browser to the server for xdebug to do its magic. there are many ways to set this up, including browser plugins. [learn more here](https://xdebug.org/docs/remote). 

backend: postgres
------
default port can be inspected in the docker-compose.yml file.  
TODO

frondend: javascript/css
------
source maps for javascript and css are build with gulp and include 3rd party libraries. they can be found next to the transformed public javascript/css files. javascript files will be minified and merged together. css is generated via _less_. default port can be inspected in the docker-compose.yml file.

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