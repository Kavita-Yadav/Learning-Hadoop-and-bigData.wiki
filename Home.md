Welcome to the Learning-Hadoop-and-bigData wiki!

##################################

**Overview and History of Hadoop**

##################################

**What is Hadoop?**
" An open source software platform for distributed storage and distributed processing of very large data sets on computer clusters built from commodity hardware"

**Hadoop History**
- Google published GFS(Google File System) and MapReduce papers in 2003-2004.GFS is basically the foundation of the idea behind How Hadoop does its distributed storage. GFS is inspired Hadoop's distributed data storage and MapReduce is inspired Hadoop's distributed processing.
- Yahoo! was building "Nutch", an open source web engine at the same time.
- Hadoop was primarily driven by Doug Cutting and Tom White in 2006.

**Why Hadoop?**
Data is just too big these days(terabyte per day). So one PC is not going to cut it anymore.
- Hadoop keep track of what's available on your cluster and fail over automatically to backup copies if needed.
- Processing time is better because of parallel processing. 
- Hadoop is not just for batch processing anymore. It is scaling vertically and Horizontally.
- Vertical Scaling does not cut Disk seek times, Hardware failure and Processing times.
- Horizontal scaling is linear in Hadoop.

**Hadoop Ecosystem**

_1. Core Hadoop Ecosystem:_
- Apache Ambari: give view of everything that runnning on our cluster(basically UI).
- Pig: It is best suitable for them who don't know programming language but familiar with scripting language. In Pig, high level API allow to write simple script. It will give result just by query instead of writing a big JAVA/PYTHON code.
- Hive: It is more like SQL database.
- MapReduce: It is programming model that allows data processing in entire cluster.
- Tez: Produce more optimal plan to execute queries.
- Spark: Run query for data by writing program in Scala/Python extremely fast.
- HBase: Expose data on two transactional platform cluster. Used for datastore.
- Yarn: Manage resources on system.
- Mesos: Resource manager of cluster just like yarn.
- Storm: Processing streaming data in real time instead of batch.
- Zookeeper: Keeping track of which node is UP/DOWN.
- Oozie: Scheduling jobs on our cluster.
- HDFS: Store backup copy of data.
- Sqoop: Connector between Hadoop and Relational DB.
- Flume: Listen web logs on large scale in real time.
- Kafka: Collect data from different cluster and broadcast them into Hadoop cluster.

_2. External Data Storage:_
used for import and store data.
- MySQL 
- Cassandra
- mangoDB

_3. Query Engines:_
- Apache Drill: Allow to write NoSQL queries. Work with HBase, mangoDB, etc.
- Hue: Work with cloudera
- Apache Phonex: Work with queries(UI).
- Presto: Query entire cluster.
- Apache Zeppelin: UI to interact with cluster.