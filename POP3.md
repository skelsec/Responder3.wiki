# What it does
POP3 and POP3S implementation that sends the current time to an arbitrary value

# Capabilities
* Credential grabber
* STARTTLS support (STLS)

# Config parameters
### Banner
Specifies what string should be sent to the client upon connection. Can be set via the ```banner``` parameter.
### STARTTLS context
Specifies the SSL context to be used when client initiates the ```STLS``` command. Can be set via the ```ssl_ctx``` parameter.
### Server salt
Specifies the server salt value used for ```APOP``` authentication. Can be set via the ```salt``` parameter.