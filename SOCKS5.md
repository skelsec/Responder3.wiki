# What it does
SOCKS5 implementation that grabs logon credentials.
Has multiple modes of operation.

# Capabilities
* Credentials grabber
* Full SOCKS5 implementation
* Can act as a redirect proxy

# Config parameters
### Credentials
Dictionary that specifies users that are allowed to log in. Only meaningful in ```NORMAL``` or ```EVIL``` mode of operation. Can be set via the ```creds``` parameter.
### Authentication type
Specifies what authentication the server requests from the client. The following modes can be set:  
1. ```NOAUTH``` No authentication required
2. ```PLAIN``` Plaintext authentication (username, password) is required

Can be set via the ```authtype``` parameter.
### Proxy mode
Specifies the mode of operation for the proxy. The following modes can be set:   
1. ```OFF``` No proxying will take place.
2. ```NORMAL``` Server will act as a normal SOCKS5 proxy server, tunneling connections.
3. ```EVIL``` In this mode, all incoming connections will be proxied accorting to the ```proxytable``` parameter set in the config.

Can be set via the ```proxymode``` parameter. 