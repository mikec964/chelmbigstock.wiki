If you're following the steps to install Hadoop 2.6.0 in pseudo-distributed mode, here are some troubleshooting tips.

After `bin/hadoop jar share/hadoop/mapreduce/hadoop-mapreduce-examples-2.6.0.jar grep input output 'dfs[a-z.]+'`, skim through the output file. You'll see:

#### No job jar file set
    WARN mapreduce.JobSubmitter: No job jar file set.  User classes may not be found. See Job or Job#setJar(String).

I don't know about this one.

#### Native Hadoop library
    WARN util.NativeCodeLoader: Unable to load native-hadoop library for your platform... using builtin-java classes where applicable

If you're on a Mac, ignore this for now. This doesn't change the operation, though non-native may run slower.

#### Input paths to process
    INFO input.FileInputFormat: Total input paths to process : 31
    INFO mapreduce.JobSubmitter: number of splits:31

This should match the number of files you uploaded into the input directory.

#### URL to track job
    INFO mapreduce.Job: The url to track the job: http://localhost:8080/

#### Per Map
```
15/04/04 13:59:28 INFO mapred.LocalJobRunner: Starting task: attempt_local1899262519_0001_m_000000_0
15/04/04 13:59:28 INFO util.ProcfsBasedProcessTree: ProcfsBasedProcessTree currently is supported only on Linux.
15/04/04 13:59:28 INFO mapred.Task:  Using ResourceCalculatorProcessTree : null
15/04/04 13:59:28 INFO mapred.MapTask: Processing split: hdfs://localhost:9000/user/hadoop/input/log4j.properties:0+11291
15/04/04 13:59:28 INFO mapred.MapTask: (EQUATOR) 0 kvi 26214396(104857584)
15/04/04 13:59:28 INFO mapred.MapTask: mapreduce.task.io.sort.mb: 100
15/04/04 13:59:28 INFO mapred.MapTask: soft limit at 83886080
15/04/04 13:59:28 INFO mapred.MapTask: bufstart = 0; bufvoid = 104857600
15/04/04 13:59:28 INFO mapred.MapTask: kvstart = 26214396; length = 6553600
15/04/04 13:59:28 INFO mapred.MapTask: Map output collector class = org.apache.hadoop.mapred.MapTask$MapOutputBuffer
15/04/04 13:59:28 INFO mapred.LocalJobRunner: 
15/04/04 13:59:28 INFO mapred.MapTask: Starting flush of map output
15/04/04 13:59:28 INFO mapred.MapTask: Spilling map output
15/04/04 13:59:28 INFO mapred.MapTask: bufstart = 0; bufend = 279; bufvoid = 104857600
15/04/04 13:59:28 INFO mapred.MapTask: kvstart = 26214396(104857584); kvend = 26214364(104857456); length = 33/6553600
15/04/04 13:59:28 INFO mapred.MapTask: Finished spill 0
15/04/04 13:59:28 INFO mapred.Task: Task:attempt_local1899262519_0001_m_000000_0 is done. And is in the process of committing
15/04/04 13:59:28 INFO mapred.LocalJobRunner: map
15/04/04 13:59:28 INFO mapred.Task: Task 'attempt_local1899262519_0001_m_000000_0' done.
15/04/04 13:59:28 INFO mapred.LocalJobRunner: Finishing task: attempt_local1899262519_0001_m_000000_0
```

#### Path is not a file
    WARN mapred.LocalJobRunner: job_local1899262519_0001
java.lang.Exception: java.io.FileNotFoundException: Path is not a file: /user/hadoop/input/hadoop

I think this happens when you have a folder inside the input directory.

