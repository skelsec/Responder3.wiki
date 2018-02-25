# What it does
A really basic DNS server. 
Not a poisoner: Obviously you'd need to trick a client to use your DNS server first.

# Capabilities
Supports IPv4 and IPv6  
Supports TCP and UDP  
Supports DNS proxying (passthru)  
  
# Setup
## Analyse mode
The default functionality of the DNS poisoner is to listen to all incoming requests and log them.  
This can be achieved with the following setting:
```
servers = 
[
	{ 
          'handler' : 'DNS',
          'bind_iface': '<iface_name>',
	},
]
```
## Poisoner mode
In the poisoner mode the DNS server reads the ```spooftable``` list from the settings which must contain the target entries as  in the following form:  
``` {<dns_name_regexp> : <spoof IP address> }``` 
Summary: the  ```spooftable``` is a list of dictionaries, where each dictionary has one key-value element.
This might be confusing at first but this was the solution to be able to keep the order of spooftable-lookups even if the settings are coming from a JSON file.
### Example
```
servers = 
[
	{ 
          'handler' : 'DNS',
          'bind_iface': '<iface_name>',
          'mode': 'spoof',
          'spooftable': [
              {'github.com' : '::1'},
              {'.*' : '192.168.44.23'},
           ],
	},
]
```
With this example, all requests matching ```github.com``` will be spoofed with the IPv6 address of ```::1``` whereas everything else will be spoofed with the IPv4 address of ```192.168.44.23```
### BAD EXAMPLE -do not do this!!!! -
```
servers = 
[
	{ 
          'handler' : 'DNS',
          'bind_iface': '<iface_name>',
          'settings': {
              'mode': 'spoof',
              'spooftable': [
                  {'.*' : '192.168.44.23'},
                  {'github.com' : '::1'},
              ],
           },
	},
]
```
As you may see the difference between the good example and this is the order in which the spooftable entries are specified. In this case the ```github.com``` request will be spoofed with the IPv4 address of ```192.168.44.23``` because the matching of the domain names is done in the exact order that is in the settings.  

## Passthru feature (DNS proxy)
This is a capability that enables the DNS poisoner to poll an actual DNS server when it encounters a request that is not in the list of spoofable addresses.  
It is possible to relay between interfaces (for example, if you have a separate interface to spoof and another one with internet access) and also relaying between IPv4 and IPv6 addresses.  
Relaying between TCP client and UDP server or UDP client and TCP server is not supported. (PR is welcome :) )
### Example
```
servers = 
[
	{ 
          'handler' : 'DNS',
          'bind_iface': '<iface_name>',
          'settings': {
              'mode': 'spoof',
              'spooftable': [
                  {'github.com' : '::1'},
              ],
              'passthru': {
                  'dnsserver': '8.8.8.8:53',
		  'bind_iface' : '<interface_name>',
               },
           },
	},
]
```
In this example all DNS requests will be relayed to google's DNS server, except for requests to resolve the domain name ```github.com```.
