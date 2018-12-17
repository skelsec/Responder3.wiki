=======================================
OUTDATED, DO NOT USE!
=======================================
Startup mechanism
The startup (eg. the initialization of servers) is performed by the Responder3.py script which does the following.
1. Creates a shared multiprocessing.Queue object that will serve as an input pipe for the logging process.
2. Creates a shred manager.dict object whose main purpose is to speed up the reverse DNS lookups. When a client connects to any of the sockets an rdns lookup is automatically performed on the client's IP address. Since it takes a lot of time it is preferred to cache the IPs which were already looked up.
3. Enumerates all interfaces on the server (responder3.core.interfaceutils)
4. Reads (or imports, depending on the format) the configuration file and does an initial parsing on the logging settings and each of the server binding settings (creating responder3.core.serverprocess.ServerProperties objects).
5. Start the logging process, sharing the pipe and the log-specific settings with the new process.
6. Based on the settings it starts creating new processes, one for each servertype*bind interface*bind port. Yes, spawning new processes can be slow but this was a design choice that comes with some additional benefits, major one is keeping servers safe from each other's problems (eg. thread blocking, parsing errors...). Server settings are passed during forking via responder3.core.serverprocess.ServerProperties objects.
7. If everything is succsessful Responder3.py blocks until all server processes finished, or you exit.


Block diagram

```
                                                             +-----------------+
                                                     +------->Server process(1)|
                                                     |       +-----------------+
                                                     |       +-----------------+
                     +------------------------+      | +----->Server process(2)|
  +-----------+      |                        +------+ |     +-----------------+
  |config file+------>                        |        |
  +-----------+      |    Responder3.py       +--------+
                     |                        |
                     |                        +--------+     +-----------------+
                     +------------+-----------+        +----->Server process(n)|
                                  |                          +-----------------+
                                  |
                                  |
                        +---------v----------+
                        |                    |
                        |  LOG Process       |
                        |                    |
                        +--------------------+


