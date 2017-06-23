This is an overview of the Chaskis architecture.

There are several threads that run during an IRC connection.

## Threads

### Reader Thread
This thread's sole job is to read an IRC line from the server, and enqueue the line to the parsing thread's event queue.  It will also handle reconnecting if we lose connection.

### Parsing Thread
This is the main event queue thread.  Each time a line is read from the server, the line is enqueued to the parsing thread's event queue.  The line will then be send through EVERY handler that is registered with Chaskis, one at a time.  Handlers will then add events to the writer thread's queue if the line it received a line it was looking for.

The parsing thread is its own synchronization context.  This means that if your handler is going to do a "heavy" workload (e.g. writing to a file, doing an HTTP request, accessing a database, etc), which means async/await is supported.  Calling await on a Task will run the task in a worker thread, and when the worker thread is completed, the code that comes after the await will be enqueued to the parsing thread's event queue.

### Writer Thread
This thread is an event queue.  When the bot needs to write a line to the IRC server, the line is enqueued to the writer thread's event queue.  The event queue will then write the line to the server, and then wait for the specified rate limit time before dequeuing another event and sending it out to the server.

### Watchdog Thread

### Scheduling Thread