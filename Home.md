Welcome to the Predictive-Analysis wiki!

# Introduction
Big Data and Machine Learning Platform for Predictive Maintenance to minimize downtown in Manufacturing. Data Can be imported from a RDBMS database using SQOOP or a Simple CSV file. HDFS is used to store data. Hive is used for interacting with this data. Apache Spark's inbuilt Machine Learning library MLlib is used for machine learning algorithms such as k-means Clustering. 
Hadoop is used in standalone mode or pseudo-distributed mode.  

# Version
Hadoop 2.7.2
Spark 1.6.2
Hive 2.1.0
Sqoop 1.4.6

# Error Handling 
## If Datanode doesn't startup
Shut Down all hadoop processes
rm -Rf hadoop-username
./bin/hadoop namenode -format

# Hints
When configuring Hive don't Waste your time on Derby.
