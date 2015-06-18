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
 
####typical website based install
     - create a directory called httpd in your base install 
     - copy the contents of [default_http](https://github.com/CHGLongStone/just-core-stub/tree/master/APIS/default_http) into your new httpd directory
     - create a directory called /api/ in your httpd directory 
     - copy the contents of [stub_AJAX](https://github.com/CHGLongStone/just-core-stub/tree/master/APIS/stub_AJAX) into your new httpd/api/ directory
    - set the virtual host configuration
```
<Directory [base_path]/[install_instance]/httpd>
	DirectoryIndex index.php
	AllowOverride All
	Order allow,deny
	Allow from all
	SetEnv APPLICATION_ENV "DEV"
</Directory>
```
####typical api based install
   * copy the [stub_AJAX](https://github.com/CHGLongStone/just-core-stub/tree/master/APIS/stub_AJAX) directory into your own directory 
   * configure your web application server to allow access to this directory
    - set the virtual host configuration
```
<Directory [base_path]/[install_instance]/APIS/[myDirectory]>
	DirectoryIndex index.php
	AllowOverride All
	Order allow,deny
	Allow from all
	SetEnv APPLICATION_ENV "DEV"
</Directory>
```

####stub_AJAX example
[[project name]/APIS/stub_AJAX ](https://github.com/CHGLongStone/just-core-stub/wiki/stub_AJAX-example)



