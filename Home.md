
#Application Structure

 
 <br> <br> <br>

###The Layout
the expected install is expected to use composer https://getcomposer.org/

[project name]/
	composer.json
	composer.phar
	init.php
	/




 <br> <br> <br>
####JCORE/[APIS]
contains example API's (SOA, ReST, basic HTTP) as well as the "default_admin_api" 
if you want to expose this you can create a symlink under the http directory.
the API directory itself can contain as little as the index file and the config file. 

All of the application business logic should be contained in separate directory ie SERVICES.
####APPLICATION CONFIGURATION 
#####[INSTALL]/CONFIG/AUTOLOAD


JCORE uses *.php files for almost all configuration settings in a similar manner to Zend Framework configurations. 
files use the name spaces
error.php - an example file
error.global.php - a global file (across repository installs)
error.local.php - a file local to the particular instance

These configuration files are loaded in the sequence *.global.php, *.local.php and the configuration arrays are *squashed* with the later definition taking precedence.

 CACHE_SOURCE, DATA and LOG are discussed in those subsections
pay particular attention to connections with MySQL when using multiple data sources

####JCORE/[CORE]
the foundation. Authentication/Authorization, Cache (opcode and data), Exception, Localization, LIB (3rd party tools), Load (bootstrap and autoload ) ,  Package utilities, Templater and Transport layer 
####JCORE/[PLUGINS]
default directory for packages and some example packages 
####JCORE/[PACKAGES]
default directory for packages and some example packages 
####JCORE/[TEMPLATES]
example templates for various file types CSS, HTML, Javascript, PHP and XML

####JCORE: [PACKAGES] vs [PLUGINS]

Given that JCORE is explicitly SOA plugins are meant to be discrete service objects/sets. Packages can be understood as collections of plugins to create an application or more complex API


[[project_screenshots]]