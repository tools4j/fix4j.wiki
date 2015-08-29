Initial Thoughts

* Schedules: Daily and Weekly
* Resets: Logon, Logoff, Daily
* Metrics gathering: Queue times, Round trip latency, Messages/sec, etc.
* Persistence: Chronicle etc. for storing messages in queues?
* Configure to use Heartbeat (as per standard FIX) or TestRequest
* Java 8 for all the lambda goodness
* How do we feel about "bags of tags" over typed specific messages
* Ability to readily switch on message types and tags:
 * Please, no more if (getMsgType().equals(...)) { ... }!
 * Perhaps use some way to convert message type to an integer for switching purposes?
 * Perhaps ability to register for specific MessageTypes so the dispatching can be done inside the engine instead of application code?
 * All this is much easier in Java 8 now
* Fixed-widths possible for many fields such as sequence number, comp IDs, timestamps, etc.
* Separate validation of wellformedness from content. QF conflates these two and it's rarely helpful
* Listen for proper session status updates: disconnected; connected; logged off; logged on; ready for trading
* Perhaps start by getting two clients to negotiate logon (ignoring compids, passwords, etc.) and then start heartbeating? Would be cool to get just that far to begin with.
