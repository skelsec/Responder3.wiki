# What it does
MYSQL implementation that grabs logon creds.

# Capabilities
* Credentials grabber

# Config parameters
### Server version string
String indicating the server version, can be altered/set by specifying the ```server_version``` parameter in the server's config.
### Server challenge
The challenge set by the server to the client, can be altered/set by specifying the ```server_challenge``` parameter in the server's config.
### Authentication type
Selects which authentication type the server should support. Can be set via the ```auth_type``` parameter. Available options:
1. ```SECURE```:  
This is the default settings in MYSQL clients.
2. ```OLD```:
This auth method was used a long time ago, some clients might still support it.
3. ```PLAIN```
This method will yield plaintext credentials uplon login, BUT newer client versions only support this login method if it's explicitly enabled in the client.