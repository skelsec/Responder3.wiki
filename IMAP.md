# What it does
IMAPv4 and IMAPSv4 implementation that grabs logon credentials.

# Capabilities
* Login credentials grabber
* STARTTLS command support

# Config parameters
List of available config parameters  
### Banner
You can set the IMAP server's banner via setting the ```banner``` parameter in the IMAP server's settings in the config fle.
### STARTTLS
You can set your own SSL context to be used for the ```STARTSSL``` command by setting the ```ssl_ctx``` parameter in the IMAP server's settings in the config file.