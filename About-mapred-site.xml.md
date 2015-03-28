
```
<?xml version="1.0"?>
<?xml-stylesheet type="text/xsl" href="configuration.xsl"?>
<!--
  Licensed under the Apache License, Version 2.0 (the "License");
  you may not use this file except in compliance with the License.
  You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

  Unless required by applicable law or agreed to in writing, software
  distributed under the License is distributed on an "AS IS" BASIS,
  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
  See the License for the specific language governing permissions and
  limitations under the License. See accompanying LICENSE file.
-->

<!-- Put site-specific property overrides in this file. -->
<!-- http://hadoop.apache.org/docs/stable/hadoop-mapreduce-client/hadoop-mapreduce-client-core/mapred-default.xml -->
<!-- You can replace r2.6.0 with the keyword stable -->

<configuration>
	<!-- Use mikec:54311 for cluster, localhost:9001 for pseudo-distributed -->
<!--     <property>
        <name>mapred.job.tracker</name>
		<value>localhost:9001</value>
    </property>
 -->
    <!-- Increase MAP tasks of a job -->
<!--     <property>
        <name>mapred.tasktracker.map.tasks.maximum</name>
        <value>2</value>
     </property>
 -->
    <!-- Increase REDUCE tasks of this machine -->
<!--     <property>
        <name>mapred.tasktracker.reduce.tasks.maximum</name>
        <value>4</value>
     </property>
 -->
    <!-- Increase REDUCE tasks of a job -->
<!--     <property>
        <name>mapred.reduce.tasks</name>
        <value>4</value>
     </property>
 --></configuration>
```
