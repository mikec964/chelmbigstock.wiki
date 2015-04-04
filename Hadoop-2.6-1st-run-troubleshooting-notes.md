If you're following the steps to install Hadoop 2.6.0 in pseudo-distributed mode, here are some troubleshooting tips.

After `bin/hadoop jar share/hadoop/mapreduce/hadoop-mapreduce-examples-2.6.0.jar grep input output 'dfs[a-z.]+'`, skim through the output file. You'll see:

If you're on a Mac, ignore this for now.

    WARN util.NativeCodeLoader: Unable to load native-hadoop library for your platform... using builtin-java classes where applicable

This should match the number of files you uploaded into the input directory.

    INFO input.FileInputFormat: Total input paths to process : 31
    INFO mapreduce.JobSubmitter: number of splits:31

