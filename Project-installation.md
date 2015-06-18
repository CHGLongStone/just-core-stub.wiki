####Menu
* [Project Summary](https://github.com/CHGLongStone/just-core-stub/wiki)
* [APIs](https://github.com/CHGLongStone/just-core-stub/wiki/APIs)
* [INSTALLATION](https://github.com/CHGLongStone/just-core-stub/wiki/Project-Installation)
* []()


##Project install

###1)
- git clone the project to your environment 

###2)
  you will need to have access to a shell in your environment that supports curl and php at the command line to use the install script

`[projectname]/install.sh`
```
curl -sS https://getcomposer.org/installer | php
php composer.phar self-update
php composer.phar install
php composer.phar update
php composer.phar dump-autoload --optimize 
```
###3) 
  edit the configuration files `[projectname]/CONFIG/AUTOLOAD`
   
[Application Configuration](https://github.com/CHGLongStone/just-core-stub/wiki#application-configuration)