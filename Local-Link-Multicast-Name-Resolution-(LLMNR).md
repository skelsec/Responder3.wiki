# What it does
An LLMNR server implementation that listens for LLMNR requests on the standard multicast address of LLMNR addresses ('224.0.0.252' and 'FF02:0:0:0:0:0:1:3' for IPv4 and IPv6) and replies if the requested domain name matched any of the pre-specified names in the poison table.

# Capabilities
Supports IPv4 and IPv6
  
# Setup
## Analyse mode
The default functionality of the LLMNR poisoner is to listen to all incoming requests and log them.
This can be achieved with the following setting:
```
servers = 
[
	{ 
          'handler' : 'LLMNR',
          'bind_iface': '<iface_name>',
	},
]
```
## Poisoner mode
In the poisoner mode the LLMNR server reads the ```spooftable``` list from the settings which must contain the target entries as  in the following form:  
``` {<domain_name_regexp> : <spoof IP address> }``` 
Summary: the  ```spooftable``` is a list of dictionaries, where each dictionary has one key-value element.
This might be confusing at first but this was the solution to be able to keep the order of spooftable-lookups even if the settings are coming from a JSON file.

### Example
```
servers = 
[
{
    'bind_iface': '<iface_name>',
    'handler' : 'LLMNR', 
    'bind_family': 4,
         'settings': {
             'mode': 'spoof',
             'spooftable': [
                  {'github.com' : '127.0.0.2'},
                  {'.*' : '192.168.44.23'},
              ],

         },
}
]
```
With this example, all requests matching ```github.com``` will be spoofed with the IPv4 address of ```127.0.0.2``` whereas everything else will be spoofed with the IPv4 address of ```192.168.44.23```