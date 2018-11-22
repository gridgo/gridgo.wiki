Journaling is the ability to persists incoming requests so that they can be replayed later. It's crucial for a in-memory engine since RAM is volatile. Journaling matches perfectly with event-driven programming, especially event sourcing model. This proposal is to implement Journaling in Gridgo, based on the LMAX architecture.

## idea

There are 3 parts of Journaling that can be discussed independently: storing the events, replaying the events and compacting the events.

1. Storing the events:

Storing the events is quite simple. We only need a data storage suitable for inserts and guarantees order. In LMAX they are using log files, but there are many suitable candidates: Kafka, MySQL, Sqlite. For MySQl and Sqlite, we need to keep the order using either timestamp or an auto-increment column. Also we want the journaling engine to be pluggable that can be easily changed as need arises.

Because the engine can be changed, so we need a way to convert from one engine to another. The easiest way would be to fetch everything from the old engine and dump it into the new one.

We can also make use of the existing Connector framework, so we don't need to duplicate code.

Another important thing is that we should store the version number of the records, so we can use them when running the replaying/compacting. Version mismatch is quite a problem to deal with. In the worst case, developer will need to manually patch/upgrade the records.

2. Compacting the events:

This can be a parallel thread doing the compression job. Ideally, it would get the latest records, and replaying every events until that, then store the compacted version. Everything else can be deleted (*Notes*: if the data storage is not local, then the compression job should be careful when deleting old data, since other applications might need it). The second time, it would first load the compacted version, and replay all events since the last compacted index until the new last records, then store the compacted version again.

To be able to do this, the application might need to configure how they want to aggregate the records.

3. Replaying the events:

This will be executed when the application starts, to restores the old state of the application. It will executed one by one. If the backend logic has changes, there can be mismatches since the records is still the old version, and the calculated state might not be the last state of the application. Otherwise this is straightforward.

## actual proposal