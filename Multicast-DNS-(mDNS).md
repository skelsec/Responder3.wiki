# What it does
An MDNS server implementation that listens for MDNS requests on the standard multicast address of LLMNR addresses ('224.0.0.251' and 'FF02::FB' for IPv4 and IPv6 respectively) and replies if the requested domain name (A or AAAA record) matched any of the pre-specified names in the poison table.

# Capabilities
Supports IPv4 and IPv6
  
# Setup
## Analyse mode
The default functionality of the MDNS poisoner is to listen to all incoming requests and log them.
This can be achieved with the following setting:
```
servers = 
[
	{ 
          'handler' : 'MDNS',
          'bind_iface': '<iface_name>',
	},
]
```
## Poisoner mode
In the poisoner mode the MDNS server reads the ```spooftable``` list from the settings which must contain the target entries as  in the following form:  
``` {<domain_name_regexp> : <spoof IP address> }``` 
Summary: the  ```spooftable``` is a list of dictionaries, where each dictionary has one key-value element.
This might be confusing at first but this was the solution to be able to keep the order of spooftable-lookups even if the settings are coming from a JSON file.

### Example
```
servers = 
[
{
    'bind_iface': '<iface_name>',
    'handler' : 'MDNS', 
    'settings': {
             'mode': 'spoof',
             'spooftable': [
                  {'d095af77-48d5-4783-cd6d-17197ba8aa88.local' : '127.0.0.2'},
              ],

         },
}
]
```
With this example, all requests matching ```d095af77-48d5-4783-cd6d-17197ba8aa88.local``` will be spoofed with the IPv4 address of ```127.0.0.2```