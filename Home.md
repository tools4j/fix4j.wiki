Initial Thoughts

* Schedules: Daily and Weekly
* Resets: Logon, Logoff, Daily
* Metrics gathering: Queue times, Round trip latency, Messages/sec, etc.
* Persistence: Chronicle etc. for storing messages in queues?
* Configure to use Heartbeat (as per standard FIX) or TestRequest
* Java 8 for all the lambda goodness
* How do we feel about "bags of tags" over typed specific messages
* Ability to readily switch on message types and tags: No more if (getMsgType().equals(...)) { ... }!
* Fixed-widths possible for many fields such as sequence number, comp IDs, timestamps, etc.
* Perhaps start by getting two clients to negotiate logon (ignoring compids, passwords, etc.) and then start heartbeating? Would be cool to get just that far to begin with.

