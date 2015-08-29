Initial Thoughts

* Schedules: Daily and Weekly
* Resets: Logon, Logoff, Daily
* Metrics gathering: Queue times, Round trip latency, Messages/sec, etc.
* Persistence
* Java 8 for all the lambda goodness
* What do we feel about "bags of tags" over typed specific messages
* Ability to readily switch on message types and tags: No more if (getMsgType().equals(...)) { ... }!
* Fixed-widths possible for many fields such as sequence number, comp IDs, timestamps, etc.