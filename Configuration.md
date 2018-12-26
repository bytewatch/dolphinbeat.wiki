# Checkpoint options
When dolphinbeat pushs incremental update into sinks continuously, the progress infos (or checkpoints) of each sink are saved at specified interval, default is every 10 seconds.

Checkpoints can help dolphinbeat recover faster when crash recover. After recovering, dolphinbeat will know the binlog position or GTID_SET at which it can continue to pull binlog from MySQL.

## Sample configuration
```
[checkpoint]
  interval = 10
  storage = "file"
  dir = "../etc"
  #storage = "zookeeper"
  #zk_hosts = "172.17.0.2:2181"
  #zk_path = "/dolphinbeat/ckp"
```

Following are options about checkpoint.

#### interval
The interval time at which dolphinbeat saves checkpoints. It is in seconds.


#### storage 
The storage of checkpoints, can be:
* file
* zookeeper

Checkpoints are saved in file default, if you want to have a high availability dolphinbeat, you **should** save it in zookeeper.

If "file" choosed,  you should also set **dir** options.

If "zookeeper" choosed, you should alse set **zk_hosts** and **zk_path**.




