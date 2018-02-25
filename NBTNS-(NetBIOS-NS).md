# What it does
A NetBIOS server implementation that listens for NetBIOS-NS requests on the broadcast address and replies if the requested name matched any of the pre-specified names in the poison table.

# Capabilities
Supports IPv4 only (IPv6 is not supported according to MSDN)
  
# Setup
## Analyse mode
The default functionality of the NBTNS poisoner is to listen to all incoming requests and log them.
This can be achieved with the following setting:
```
servers = 
[
	{ 
          'handler' : 'NBTNS',
          'bind_iface': '<iface_name>',
	},
]
```
## Poisoner mode
In the poisoner mode the NBTNS server reads the ```spooftable``` list from the settings which must contain the target entries as  in the following form:  
``` {<netbios_name_regexp> : <spoof IP address> }``` 
Summary: the  ```spooftable``` is a list of dictionaries, where each dictionary has one key-value element.
This might be confusing at first but this was the solution to be able to keep the order of spooftable-lookups even if the settings are coming from a JSON file.

### Example
```
servers = 
[
{
    'bind_iface': 'ens37',
    'handler' : 'NBTNS', 
    'bind_family': 4,
         'settings': {
             'mode': 'spoof', #mode can be either analyse or spoof
             'spooftable': [
                  {'github.com' : '127.0.0.2'},
                  {'.*' : '192.168.44.23'},
              ],

         },
}
]
```
With this example, all requests matching ```github.com``` will be spoofed with the IPv4 address of ```127.0.0.2``` whereas everything else will be spoofed with the IPv4 address of ```192.168.44.23```