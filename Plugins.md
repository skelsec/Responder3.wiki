Plugins for the logging functionality can be easily loaded via the appropriate settings in the configuration file, however some steps must be taken before loading the plugin.  

Before using any plugins the following criteria must be met:
* Python3.7 or above is installed
* Responder3 is installed via either ```setup.py``` or ```pip```
* Plugin and all prerequisites are installed via either ```setup.py``` or ```pip```

### Loading the plugin
Plugins can be loaded by specifying the ```handlers``` option in the ```logsettings``` parameter. Example:  
```
logsettings = {
	'handlers' : {
		'<plugin_name>': ['<plugin_config_dict_1>', '<plugin_config_dict_2>', ....],
	},
        <plugin_config_dict_1>' : { },
        <plugin_config_dict_2>' : { },
	<------- logsettings cont'd ------->
}
```
The example below will load one instance of the ```responder3_remote_ws``` plugin and send the settings
```
logsettings = {
	'handlers' : {
		'remote_ws': ['remote_ws'],
	},
        'remote_ws': {
		'mode': 'CLIENT',
		'server_url' : 'wss://127.0.0.1:6666',
		'ssl_ctx' : {
			'protocols'  : 'PROTOCOL_SSLv23',
			'options'    : 'OP_CIPHER_SERVER_PREFERENCE',
			'verify_mode': 'CERT_REQUIRED',
			'server_side': False,
			'check_hostname' : False,
			'ciphers'    : 'ALL',
			'certfile'   : 'test_client.crt',
			'keyfile'    : 'test_client.pem',
			'cafile'     : 'r3testCA.crt',
		},
	},
	<------- logsettings cont'd ------->
}

```
The plugin name in the configuration file omits the ```responder3``` part of the package name.  
The plugins are loaded dynamically based on their names.
Multiple plugins of the same type can be loaded with different settings by extending the list of settings for the handler specification.


