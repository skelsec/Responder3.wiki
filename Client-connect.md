When server process starts it creates a socket based on the server settings that was passed to it. Then -depending on the socket type- it starts a coroutine which is either a UDPServer or a coroutine returned by asyncio.start_server (in case the socket is TCP).  
Both coroutines use the same callback (accept_client) when a new client connects.  
The accept_client function initializes the server template (that is the actual server implementation) with the session objects and the communication objects (reader and writer), and then creates an asyncio.Task with the servertemplate's run function (which MUST be an asyncio coroutine).  
The newly created Task is then scheduled to execute immediately.

Block diagram
```
+--------------+
|Server process|
|main coroutine|
+------+-------+
       |
       |  call static function
       v
+------+-------+
|accept_flient |
|    (fnct)    |
+-------+------+
        |
        | Creates new Task
        |
+-------v----------+
|ServerTemplate.run|
|     (fnct)       |
+------------------+
