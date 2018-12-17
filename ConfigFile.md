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
List of dictionaries where each dict specifies one server module and the startup-settings for that module.  
Basic example:  
```
# this starts one FTP server on 21/TCP, but interface name 
# and IP version needs to be specified in the command line!
servers = [
	{
		'handler'    : 'FTP',
	},
]
```  
Every server module has the following optional parameters:  
* ```bind_port```  
A list of port/protocol touples to listen on.   
* ```bind_iface```
The name of the interface to listen on.
* ```bind_family```
Defines the IP version (4 or 6) to listen on.
* ```bind_sslctx```
Creates an SSL context and wraps the listening socket with it. More on this below in the ```SSL context``` section.  
* ```settings```
This parameter is completely server-specific, and will be passed to the server module for initialization when a client connects to it. It is used in nearly all server modules to specify modes of operation, crypto materials etc.  

The following example shows the appropriate parameters to start an HTTPS server on port 8080/TCP on IPv4 on Localhost:  
```
servers = [
	#Below is the config for HTTPS server on port 8080. 
	#The certificate and key file are supplied in 'certfile' and 'keyfile'.
	#Please use full path to file to make sure responder3 can find them
	#
	{
		'handler'    : 'HTTP',
		'bind_port'  : [(8080, 'tcp')],
		'bind_iface' : 'lo',
		'bind_family': 4,
		'bind_sslctx': {
			'protocols'  : 'PROTOCOL_SSLv23',
			'options'    : 'OP_CIPHER_SERVER_PREFERENCE',
			'verify_mode': 'CERT_NONE',
			'ciphers'    : 'ALL',
			'certfile'   : 'C:\\XXX\\responder3\\tests\\testca\\test_server.crt',
			'keyfile'    : 'C:\\XXX\\responder3\\tests\\testca\\test_server.pem',
				
		},
	}
```

# Optional parameters
#### ```remote_manager```  
This settings tells the core to start up as a client or a server.  
* ```CLIENT``` mode  
In client mode the responder3 will connect to a server specified in the ```server_url``` parameter, and constantly send all logs to the server. Also it can be remotely controlled by the server, allowing full control of the reponder3 functionalities. It takes no config parameters, but can be set to use SSL certificates for client authentication with the ```ssl_ctx``` parameter.
Example setup:  
```
remote_manager = {
	'mode' : 'CLIENT',
	'config' : {},
	'server_url' : 'ws://127.0.0.1:9191',	
}
```  
* ```SERVER``` mode  
Allows connections from multiple clients simultaneously, retrieves logs from clients and can execute commands remotely. The retrieved logs will be passed to the same log mechanism as the local logs, so the plugins can process them seamlessly.  
Also it can be set up to authenticate clients via SSL certificates. (you'd need to set up your own CA)
Example setup:  
```
remote_manager = {
	'mode' : 'SERVER',
	'config' : {},
	'listen_ip' : '127.0.0.1',
	'listen_port' : '9191',
}
```  
## The SSL Context
There are many cases where you wish to wrap the server or the client in an SSL tunnel. In responder3 ALL configurations for creating an SSL context is done via the same dictionary parameters. For a full exmaple see ```examples/config_ssl.py```  
### Parameters
* ```protocols``` SSL protocol version as described [here](https://docs.python.org/3/library/ssl.html#ssl.SSLContext)
* ```options``` SSL options as described [here](https://docs.python.org/3/library/ssl.html#ssl.SSLContext.options)
* ```verify_mode``` [here](https://docs.python.org/3/library/ssl.html#ssl.SSLContext.verify_mode)
* ```server_side``` Set it to ```False``` when running on client side, default is ```True```
* ```check_hostname``` [here](https://docs.python.org/3/library/ssl.html#ssl.SSLContext.check_hostname)
* ```ciphers``` [here](https://docs.python.org/3/library/ssl.html#ssl.SSLContext.set_ciphers)
  
========== Fileless cert material specification =====  
* ```certdata``` Certificate in PEM format as a string
* ```keydata``` Key in PEM format as a string
* ```cadata``` CA Certificate(s) in PEM format as string
  
========== Path-based cert material specification =====  
* ```certfile``` Path to the certificate file
* ```keyfile``` Path to the key file
* ```cafile``` PAth to the CA file

