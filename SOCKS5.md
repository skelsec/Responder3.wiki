# What it does
SOCKS5 implementation that grabs logon credentials.

# Capabilities
* Credentials grabber
* STARTTLS support
* Can receive emails

# Config parameters
### HELO message
Can be set via the ```helo_msg``` parameter.
### EHLO message
Can be set via the ```ehlo_msg``` parameter.
### Server salt
Used for the ```CRAM-MD5``` authentication method. Can be set via the ```salt``` parameter. Available 