Here's the sample output from DataNode when I got the error "Incompatible namespaceIDs".

	2015-01-24 12:17:07,285 INFO org.apache.hadoop.hdfs.server.datanode.DataNode: STARTUP_MSG: 
	/************************************************************
	STARTUP_MSG: Starting DataNode
	STARTUP_MSG:   host = Robin.local/10.31.1.134
	STARTUP_MSG:   args = []
	STARTUP_MSG:   version = 1.2.1
	STARTUP_MSG:   build = https://svn.apache.org/repos/asf/hadoop/common/branches/branch-1.2 -r 1503152; compiled by 'mattf' on Mon Jul 22 15:23:09 PDT 2013
	STARTUP_MSG:   java = 1.7.0_71
	************************************************************/
	2015-01-24 12:17:08,069 INFO org.apache.hadoop.metrics2.impl.MetricsConfig: loaded properties from hadoop-metrics2.properties
	2015-01-24 12:17:08,137 INFO org.apache.hadoop.metrics2.impl.MetricsSourceAdapter: MBean for source MetricsSystem,sub=Stats registered.
	2015-01-24 12:17:08,177 INFO org.apache.hadoop.metrics2.impl.MetricsSystemImpl: Scheduled snapshot period at 10 second(s).
	2015-01-24 12:17:08,177 INFO org.apache.hadoop.metrics2.impl.MetricsSystemImpl: DataNode metrics system started
	2015-01-24 12:17:08,944 INFO org.apache.hadoop.metrics2.impl.MetricsSourceAdapter: MBean for source ugi registered.
	2015-01-24 12:17:10,266 ERROR org.apache.hadoop.hdfs.server.datanode.DataNode: java.io.IOException: Incompatible namespaceIDs in /private/tmp/hadoop-hadoop/dfs/data: namenode namespaceID = 1632667499; datanode namespaceID = 1948213325
		at org.apache.hadoop.hdfs.server.datanode.DataStorage.doTransition(DataStorage.java:232)
		at org.apache.hadoop.hdfs.server.datanode.DataStorage.recoverTransitionRead(DataStorage.java:147)
		at org.apache.hadoop.hdfs.server.datanode.DataNode.startDataNode(DataNode.java:414)
		at org.apache.hadoop.hdfs.server.datanode.DataNode.<init>(DataNode.java:321)
		at org.apache.hadoop.hdfs.server.datanode.DataNode.makeInstance(DataNode.java:1712)
		at org.apache.hadoop.hdfs.server.datanode.DataNode.instantiateDataNode(DataNode.java:1651)
		at org.apache.hadoop.hdfs.server.datanode.DataNode.createDataNode(DataNode.java:1669)
		at org.apache.hadoop.hdfs.server.datanode.DataNode.secureMain(DataNode.java:1795)
		at org.apache.hadoop.hdfs.server.datanode.DataNode.main(DataNode.java:1812)

	2015-01-24 12:17:10,345 INFO org.apache.hadoop.hdfs.server.datanode.DataNode: SHUTDOWN_MSG: 
	/************************************************************
	SHUTDOWN_MSG: Shutting down DataNode at Robin.local/10.31.1.134
	************************************************************/


