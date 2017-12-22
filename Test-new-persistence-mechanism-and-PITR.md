- Persistent data in the new mechanism is composed of one rdb file and multiple aof binlogs. 

![ApsaraCache Persistence](https://github.com/alibaba/ApsaraCache/blob/develop/utils/images/ap1.png)

redis write aof, no longer do aof rewrite, but according to the log size, automatic segmentation, the size of a single aof log from aof-max- size control, dir directory maintained two index files:
aof-inc.index maintains an aof file currently owned by the instance, one per line, with the aof named after the created timestamp

rdb.index holds the current mapping between the full rdb and aof logs in the format:
rdb_filename aof_filename aof_offset opid
rdb, aof are binary format

Test time point recovery:

 - aof log saved at the time of each operation is executed, redis point in time recovery is to take a full rdb + one or more aof log to recover, similar to `MySQL`,` PgSQL`, etc.
Specific steps:
Start the instance
Execute bgsave, generate dump.rdb file, rdb corresponding aof file x_1.aof (see rdb.index OK)
Write n pieces of data, record the data state and the current time point t0 (unix timestamp), redis is writing aof x_n.aof
Do all kinds of changes to the data, add, delete, you need to restore the redis database state to t0
copy dir directory dump.rdb, rdb.index, x_1.aof to x_n.aof, aof-inc.index dir directory to another temporary instance, and delete aof-inc.index non-x_1.aof to x_n. aof's entry
Create the restore.timestamp file in the dir directory of the temporary instance and write the timestamp t0
Start the temporary instance, automatically load the data back to the specified point in time
Confirm that the data state of the temporary instance is consistent with the time t0
Redis has the following log when it comes to the right time:
[7656] 22 Jun 15: 04: 16.582 * restored data to timestamp 1498115056 in aof appendonly-inc-1498115050.aof
