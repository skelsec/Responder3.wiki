# What it does
NTP implementation that sends the current time to an arbitrary value

# Capabilities
* Sets time to an arbitrary value

# Config parameters
### Reference ID
I have absolutely no idea on what this does, but hey it you want to set it be my guest. It needs to be an IPv4 address. Can be set via the ```refid``` parameter.
### Fake time format
Time format string that helps to parse the custom time input. By default it's ```%b %d %Y %H:%M``` but you may set it to match your input for the parameter below. Can be set via the ```timefmt``` parameter.
### Fake time
The time value that should be sent to any client connecting to this module. It will be parsed to a datetime object, format is expected to be the one described in ```Fake time format```. Can be set via the ```faketime``` parameter.
