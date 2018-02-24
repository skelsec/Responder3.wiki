# Implementation
If one is to create a new server implementation it can be done by creating at least two classes inf the following way:
1. Define a Session class with the name of <servername>Session that inherits from responder3.core.servertemplate.ResponderServerSession. No other mandatory definitions apply here.

2. Define a server class with the name <servername> which inherits from responder3.core.servertemplate.ResponderServer
* (optional) if you need a custom socket (eg. want to change socket options, or signing up to multicast addresses) define a static function called custom_socket. This function MUST return a socket.socket object.
* define a function called "init". (NOT ```__init__``` !!!) This function will be called after the ResponderServer has finished initializing. Put your class variables here, if needed.
* define a function called run. IMPORTANT: this function MUST be an asyncio.coroutine!!!
This function will be invoked if a new client connects to the server. Put your server logic here.
3. (optional) for keeping immutable settings, or if you are dealing with UDP, create a GlobalSession class with the name <servername>GlobalSession. No inheritance is mandatory, hence no mandatory definitions.

Example:
```
import os
import random
import socket
import struct
import logging
import asyncio
import ipaddress
import traceback

from responder3.core.commons import *
from responder3.protocols.<server> import * 
from responder3.core.servertemplate import ResponderServer, ResponderServerSession

class <server>GlobalSession():
	def __init__(self, server_properties):
		self.server_properties = server_properties
		self.settings = server_properties.settings
		self.parse_settings()

	def parse_settings(self):
		#default values
		self.default_value = 1
		
		if self.settings is None:
			return
		
		else:
			if 'default_value' in self.settings:
				self.default_value = self.settings['default_value']

class <server>Session(ResponderServerSession):
	pass

class <server>(ResponderServer):
	def custom_socket(server_properties):
		sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM, socket.IPPROTO_UDP)
		sock.setblocking(False)
		sock.setsockopt(socket.SOL_SOCKET, 25, server_properties.bind_iface.encode())
		sock.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR,1)
		sock.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEPORT,1)
		sock.setsockopt(socket.SOL_SOCKET, socket.SO_BROADCAST, 1)
		sock.bind(('0.0.0.0', server_properties.bind_port))
		return sock

	def init(self):
		self.parser = <server>Message #imported from protocols
		
	@asyncio.coroutine
	def parse_message(self):
		msg = yield from asyncio.wait_for(self.parser.from_streamreader(self.creader), timeout=1)
		return msg

	@asyncio.coroutine
	def send_data(self, data, addr = None):
		yield from asyncio.wait_for(self.cwriter.write(data, addr), timeout=1)
		return

	@asyncio.coroutine
	def run(self):
		try:
			msg = yield from asyncio.wait_for(self.parse_message(), timeout=1)
			print(repr(msg))

		except Exception as e:
			traceback.print_exc()
			self.log('Exception! %s' % (str(e),))
			pass
```  
# During runtime
The server implementation has access to the following objects:
* GlobalSession (optional)  
The Globalsession object should be used for keeping settings that are immutable (which is basiaclly all setting info that is derived from the user-defined server-related setting)
This object is otional and only exists if the implementor declares this with the name of <servername>GlobalSettings (example: DHCPGlobalSettings).  
This object is also really useful when the server uses an UDP socket and you need to keep track of multiple packet from the same client.  
IMPORTANT: this object is shared among ALL connections, so be careful on what you modify and how. It will not be thread-safe, but since the underlying implementation is using asyncio, which implies only one thread being used this should not be a big concern.

* Session (mandatory)  
The Session object is created on a per-connection basis. This object holds the client connection info (address) by default.
For implementors: this is the place where you can store your server's state-machine's current state.

* Creader (you get this by-design)  
A [StreamReader](https://docs.python.org/3/library/asyncio-stream.html#asyncio.StreamReader) object if the socket is TCP, or an UDPReader object if the socket is UDP. The UDPReader object is just a lightweight wrapper around the byte buffer that is created by reading all incoming data from the socket, immitating the same buffered read capabilities what the StreamReader has.

* Cwriter (you get this by-design)  
A [StreamWriter](https://docs.python.org/3/library/asyncio-stream.html#asyncio.StreamWriter) object if the socket is TCP, or an UDPWriter object if the socket is UDP. The UDPWriter object is just a lightweight wrapper around the socket.sendto() function for the UDP socket.

* Logging functionality (you get this by-design)  
The logging queue can be reached directly by calling the self.log function which in turn will wrap your message in a unified format and send it to the logging process via the shared Queue.
There is a possibility to interface the logging Queue directly but it's not advised.
