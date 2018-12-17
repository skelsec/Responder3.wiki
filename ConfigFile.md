The vast amount of options and server types makes it impossible to create a proper command line interface for responder3.  
Therefore it has been decided that the preferred way to input necessary settings to the core will be via configuration files. Config files can be in JSON or Python format. Python format is preferred to avoid duplicate settings having to be typed multiple times.  
Example configuration files can be found in the ```examples``` folder.  

# Parameters
Config files must include the following parameters. (config dictionaries)
## ```startup```  
Sets the way responder3 should be running. Currently the following modes defined:
#### ```STANDARD```
Normal command line mode.
#### ```SERVICE```
Use this when you wish to use responder3 as a service. In this mode of operation a PID file will be created during launch, and deleted if responder3 stops.  
IMPORTANT! When using this mode the ```pidfile``` parameter must be specified in the following way:
```
startup = {
	'mode'    : 'STANDARD',  # STANDARD or DEV or SERVICE
	'settings': {
		'pidfile': "/var/run/responder.pid",  # must be defined if mode==SERVICE, other modes ignore this
	},
}
```
#### ```DEV```
This mode is used when developing the core/server modules. Adds additional verbosity and logging functionality.

## ```logsettings```
Specifies how the logging module should work. Currently it supports the following sub-parameters:
* ```log``` Mandatory parameter. This dictionary gets dispatched to a ```logging.dictconfig``` function. Therefore it needs the exact same parameters as described in Python's logging module.  
* ```handlers``` Optional parameter. This parameter describes if additional logging plugins should be used. For clarity: this is not part of the ```dictconfig```'s handlers parameter! More description on how to use plugins [here](https://github.com/skelsec/Responder3/wiki/Plugins) 
  
Basic example:
```
logsettings = {
	'log': {
		'version'   : 1,
		'formatters': {
			'detailed': {
				'class' : 'logging.Formatter',
				'format': '%(asctime)s %(name)-15s %(levelname)-8s %(processName)-10s %(message)s'
			}
		},
		'handlers'  : {
			'console': {
				'class': 'logging.StreamHandler',
				'level': 'INFO',
			}
		},
		'root'      : {
			'level'   : 'INFO',
			'handlers': ['console']
		}
	}
}
```

## ```servers```  

# Optional parameters
Optional parameters are used to set up the module as remote server or agent:  
## ```remote_manager```  