Replication enables the data from one database server (the master) to be copied to one or more database servers (slaves)

Advantages of Replication:
* Scale-out solutions. Example: a application has a master database and 2 slaves, master is dedicated to insert/update/delete, while reading will balance on 2 slaves. This model can improve the performance of writes and reading speed.
* Data security - because data is replicated to the slave, and slave can pause the replication process to run backup service on slave without touching to master.
* Analytics such as report, monitoring, live data, these features can get the information from slaves without affecting the performance of the master.
* Data distribution - the application can replication to create a local copy data for a remote site to use to reduce loading time of the long distance.

## How to configure replication?
Replication in MySQL supports different types of replication. The traditional method is based on replicating events from the master's binary log, and require the log files and positions in them to be synchronize. And the newer method based on global transaction identifiers.

### Binary Log File Position
Operating principle is the MySQL instance operating as the master (such as insert, update, delete) writes updates and changes as "events" to the binary log. Slaves are configured to pull and read the binary log from the master and to decide which statements to execute on the slaves.

References: https://dev.mysql.com/doc/refman/8.0/en/replication.html

