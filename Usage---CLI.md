You can use Responder3 with or without installing it. If you choose not to install then the plugins will not work.  
The following steps describe the commands in a scenario where you already have all the prerequisites installed, and ```python``` is at version 3.7  

### Quick one-liner
```python Responder3.py -I lo -4 -p examples/config.py```

## CLI parameters
* ```I```[Interface]  
Specifies the interface name where the servers will binding to. Important: This setting can be specified also via the configuration file, but the command line argument overrides the settings in the config file.
* ```4```[IP version 4]  
Server modules will binf to the IPv4 address of the specified interface. Will override the ```bind_family``` config setting in the configuration file!
* ```6```[IP version 6]  
Server modules will binf to the IPv6 address of the specified interface. Will override the ```bind_family``` config setting in the configuration file!
* ```c <config_file_path>```[JSON config file]  
Configuration file in JSON format to load.
* ```p <config_file_path>```[PYTHON config file]  
Configuration file in Python format to load.
* ```e```[Config file path from env variable]  
Configuration file is specified in the ```R3CONFIG``` environmental variable. Must be a PYTHON config file.
* ```L```[List interfaces]  
Helper option. Lists the available interface names and IPv4/6 addresses for each interfaces then exits.
* ```v```[verbose]  
Increases verbosity.
* ```h```[help]  
Displays help menu then exits.


