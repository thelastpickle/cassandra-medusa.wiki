
```
$ medusa restore-cluster --help
Usage: medusa restore-cluster [OPTIONS]

  Restore Cassandra cluster

Options:
  --backup-name TEXT              Backup name  [required]
  --seed-target TEXT              seed of the target hosts
  --temp-dir TEXT                 Directory for temporary storage
  --host-list TEXT                List of nodes to restore with the associated
                                  target host
  --keep-auth / --overwrite-auth  Keep/overwrite system_auth as found on the
                                  nodes
  -y, --bypass-checks             Bypasses the security check for restoring a
                                  cluster
  --verify / --no-verify          Verify that the cluster is operational after
                                  the restore completes,
  --keyspace TEXT                 Restore tables from this keyspace
  --table TEXT                    Restore only this table
  --use-sstableloader             Use the sstableloader to load the backup
                                  into the cluster
  --help                          Show this message and exit.
```

## Topologies match between the backup and the restore cluster
In this section, we will describe procedures that apply to the following cases:

* Vnodes are not used (single token) + both the backup and the restore cluster have the exact same number of nodes and token assignments.
* Vnodes are used + both the backup and the restore cluster have the exact same number of nodes (regardless token assignments).

This method is by far the fastest as it replaces SSTables directly on disk.

### In place (same hardware)

In order to restore a backup for a full cluster, in the case where the restored cluster is the exact same as the backed up one:

```
$ medusa restore-cluster --backup-name=<name of the backup> --seed-target node1.domain.net
```

Medusa will need to run without `sudo` as it will connect through ssh to all nodes in the cluster in order to perform remote operations. It will, by default, use the current user to connect and rely on agent forwarding for authentication (you must ssh into the server using `-A` to enable agent forwarding).
The `--seed-target` node is used to connect to Cassandra and retrieve the current topology of the cluster. This allows Medusa to map each backup to the correct node in the current topology.

The following operations will take place:

* Stop Cassandra on all nodes
* Check that the current topology matches the backed up one (if not, will fallback to the next section, using the sstableloader)
* Run `restore-node` on each node in the cluster
* Start Cassandra on all nodes


### Remotely (different hardware)

In order to restore a backup of a full cluster but on different servers.
This can be used to restore a production cluster data to a staging cluster (with the same number of nodes), or recovering from an outage where previously used hardware cannot be re-used.

```
$ medusa restore-cluster --backup-name=<name of the backup> --host-list /etc/medusa/restore_mapping.txt
```

The `restore-mapping.txt` file will provide the mapping between the backed up cluster nodes and the restore cluster ones. It is expected in the following CSV format: `<Is it a seed node?>,<target node>,<source node>`

Sample file:

```
True,new_node1.foo.net,old_node1.foo.net
True,new_node2.foo.net,old_node2.foo.net
False,new_node3.foo.net,old_node3.foo.net
```

Medusa will need to run without `sudo` as it will connect through ssh to all nodes in the cluster in order to perform remote operations. It will, by default, use the current user to connect and rely on agent forwarding for authentication (you must ssh into the server using `-A` to enable agent forwarding).

* Stop Cassandra on all nodes
* Check that the current topology matches the backed up one (if not, will fallback to the next section, using the sstableloader)
* Run `restore-node` on each node in the cluster
* Start Cassandra on all nodes

By default, Medusa will overwrite the `system_auth` keyspace with the backed up one. If you want to retain the existing system_auth keyspace, you'll have to run `restore-cluster` with the `--keep-auth` flag:

```
$ medusa restore-cluster --backup-name=<name of the backup> --host-list /etc/medusa/restore_mapping.txt --keep-auth
```

## Topologies do not match between the backup and the restore cluster
In this section, we will describe procedures that apply to the other cases:

* Vnodes are not used (single token) + the backup and restore cluster have a different token assignement or a different number of nodes.
* Vnodes are used + the backup and the restore cluster have a different number of nodes.


This case will be detected automatically by Medusa when checking the topologies, but it can be enforced by adding the `--use-sstableloader` flag to the `restore-cluster` command.
This technique allows to restore any backup on any cluster of any size, **at the expense of some overhead.**

* First, the sstableloader will have to parse all the backed up SSTables in order to send them to the appropriate nodes, which can take way more time on large volumes.
* Then, the amount of data loaded into the restore cluster will be multiplied by the replication factor of the keyspace, since we will be restoring the backups from all replicas without any merge (SSTables from different backups will contain copies of the same data).
**With RF=3, the cluster will contain approximately three times the data load from the backup.** The size will drop back to normal levels once compaction has caught up (a major compaction could be necessary).

Using this technique, Cassandra will not be stopped on the nodes and the following steps will happen:

* The data model will be updated as follows:
	* The schema will be downloaded from the backup and categorized by object types into individual queries
	* Missing keyspaces will be created
	* Existing Materialized Views from the backup schema will be dropped (other MVs remain untouched)
	* Existing tables from the backup schema will be dropped (other tables remain untouched)
	* Existing User Defined Types from the backup schema will be (re)created
	* Tables from the backup will be created
	* Secondary indexes will be created
	* Materialized Views will be created
* Backup nodes will be assigned to target nodes (one target node can be responsible from zero to several backup nodes)
* Run `restore-node` on each node in the target cluster, passing a list of backup nodes as `--fqdn` and the `--sstableloader` flag
	* for each specified node in `--fqdn`:
		* Download the files from backup storage locally
		* Invoke the locally installed sstableloader to load them using the local C* instance as contact point

If your cluster is configured with the default `auto_snapshot: true` then dropping the tables will trigger a snapshot that will persist their data on disk. Medusa will not clear this snapshot after restore.

The `--keyspace` and `--table` options of `restore-cluster` command work exactly the same way as they do for the `restore-node` command.