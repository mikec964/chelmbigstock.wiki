This is the output for Hadoop 2.6.0 on Mac OS. There are warnings about the native-hadoop library. I think these are normal and cannot be remedied on Mac OS.

```
Robin:hadoop-2.6.0 hadoop$ sbin/start-dfs.sh
15/03/28 08:16:51 WARN util.NativeCodeLoader: Unable to load native-hadoop library for your platform... using builtin-java classes where applicable
Starting namenodes on [localhost]
localhost: starting namenode, logging to /Users/hadoop/hadoop/hadoop-2.6.0/logs/hadoop-hadoop-namenode-Robin.local.out
localhost: starting datanode, logging to /Users/hadoop/hadoop/hadoop-2.6.0/logs/hadoop-hadoop-datanode-Robin.local.out
Starting secondary namenodes [0.0.0.0]
0.0.0.0: starting secondarynamenode, logging to /Users/hadoop/hadoop/hadoop-2.6.0/logs/hadoop-hadoop-secondarynamenode-Robin.local.out
15/03/28 08:17:15 WARN util.NativeCodeLoader: Unable to load native-hadoop library for your platform... using builtin-java classes where applicable
Robin:hadoop-2.6.0 hadoop$ jps
81905 DataNode
81820 NameNode
82145 Jps
Robin:hadoop-2.6.0 hadoop$ 
```