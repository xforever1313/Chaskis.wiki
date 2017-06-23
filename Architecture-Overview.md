This is an overview of the Chaskis architecture.

There are several threads that run during an IRC connection.

# Reader Thread
This thread's sole job is to read an IRC line from the server, and enqueue the line to the parsing thread's event queue.  It will also handle reconnecting if we lose connection.

# Parsing Thread


# Writer Thread
This thread is an event queue.  When the bot needs to write a line to the IRC server, the line is enqueued to the writer thread's event queue.  The event queue will then write the line to the server, and then wait for the specified rate limit time before dequeuing another event and sending it out to the server.

# Watchdog Thread

# Scheduling Thread