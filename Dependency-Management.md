
 <br> <br> <br>
####[project name]/[APIS]
contains example API's (SOA, ReST, basic HTTP) as well as the "default_admin_api" 
if you want to expose this you can create a symlink under the http directory.
the API directory itself can contain as little as the index file and the config file. 

All of the application business logic should be contained in separate directory ie SERVICES.
####APPLICATION CONFIGURATION 
#####[project name]/CONFIG/AUTOLOAD


just-core uses *.php files for almost all configuration settings in a similar manner to Zend Framework configurations. 
files use the name spaces

* error.php - an example file
* error.global.php - a global file (across repository installs)
* error.local.php - a file local to the particular instance

These configuration files are loaded in the sequence *.global.php, *.local.php and the configuration arrays are *squashed* with the later definition taking precedence.

Keep your sensitive settings in *.local.php files. *.local.php files are already in the git ignore list so the will not be propagated by a sloppy programmer through your primary source control.


####[project name]/[CACHE]
default directory caching in the installed directory 

####[project name]/[SERVICES]
default directory for your own development use whatever directory structure you like 
this directory is already defined in composer to be parsed for properly name spaced files 
add other directories if you need theme or add any structure you like under 
```
	"autoload" : {
		"classmap" : [
			"SERVICES"
		]
	}
```
[Composer: Autoloading](https://getcomposer.org/doc/01-basic-usage.md#autoloading)

####just-core: [PACKAGES and PLUGINS]
use composer to include 3rd party libraries 
```
	"require" : {
		"php" : ">=5.3.3",
		"just-core/foundation" : "0.5.*",
		"just-core/foundation" : "dev-master"
	},
```

[Composer: Require](https://getcomposer.org/doc/01-basic-usage.md#the-require-key)
[Composer: Packagist](https://getcomposer.org/doc/01-basic-usage.md#packagist)
[Packagist](https://packagist.org/)

