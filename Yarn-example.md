Sample output from running Yarn.

```
Robin:hadoop-2.6.0 hadoop$ jps
1821 Jps
Robin:hadoop-2.6.0 hadoop$ sbin/start-dfs.sh
15/04/04 21:11:42 WARN util.NativeCodeLoader: Unable to load native-hadoop library for your platform... using builtin-java classes where applicable
Starting namenodes on [localhost]
localhost: starting namenode, logging to /Users/hadoop/hadoop/hadoop-2.6.0/logs/hadoop-hadoop-namenode-Robin.local.out
localhost: starting datanode, logging to /Users/hadoop/hadoop/hadoop-2.6.0/logs/hadoop-hadoop-datanode-Robin.local.out
Starting secondary namenodes [0.0.0.0]
0.0.0.0: starting secondarynamenode, logging to /Users/hadoop/hadoop/hadoop-2.6.0/logs/hadoop-hadoop-secondarynamenode-Robin.local.out
15/04/04 21:12:02 WARN util.NativeCodeLoader: Unable to load native-hadoop library for your platform... using builtin-java classes where applicable
Robin:hadoop-2.6.0 hadoop$ jps
2270 SecondaryNameNode
2165 DataNode
2356 Jps
2085 NameNode
Robin:hadoop-2.6.0 hadoop$ sbin/start-yarn.sh
starting yarn daemons
starting resourcemanager, logging to /Users/hadoop/hadoop/hadoop-2.6.0/logs/yarn-hadoop-resourcemanager-Robin.local.out
localhost: starting nodemanager, logging to /Users/hadoop/hadoop/hadoop-2.6.0/logs/yarn-hadoop-nodemanager-Robin.local.out
Robin:hadoop-2.6.0 hadoop$ jps
2509 Jps
2270 SecondaryNameNode
2165 DataNode
2476 NodeManager
2085 NameNode
2394 ResourceManager
Robin:hadoop-2.6.0 hadoop$ 
```