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

###4) 
  * determine the  [base install you would like](https://github.com/CHGLongStone/just-core-stub/tree/master/APIS) 
  * copy the example directory into your own directory 
  * configure your web application server to allow access to this directory
stub_AJAX 
#### stub_AJAX example
[project name]/APIS/stub_AJAX 
* DAO_example.php
* example.php
* index.php
* jquery-1.11.2.min.js
* README.md
* send.php
* test.php



