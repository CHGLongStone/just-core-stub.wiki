Dependency management is handled through [Composer](https://getcomposer.org/)

You can easily include other packages that are available through the [composer load mechanism](https://getcomposer.org/doc/05-repositories.md) including your own private repositories.

Composer can also add your own PSR-4 namespace compliant functions and classes into the autoload schema through the  [autoload.classmap](https://getcomposer.org/doc/01-basic-usage.md#autoloading) array. For example:

[project name]/[SERVICES] is the default directory for your own development but you can include whatever directories you like under the classmap. 
```
	"autoload" : {
		"classmap" : [
			"SERVICES"
		]
	}
```


####just-core: [PACKAGES and PLUGINS]
use composer to include 3rd party libraries 
```
	"require" : {
		"php" : ">=5.3.3",
		"just-core/foundation" : "0.5.*",
		"just-core/foundation" : "dev-master"
	},
```



