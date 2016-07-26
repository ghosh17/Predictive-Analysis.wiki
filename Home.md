Welcome to the Predictive-Analysis wiki!

# Introduction
Big Data and Machine Learning Platform for Predictive Maintenance to minimize downtown in Manufacturing. Data Can be imported from a RDBMS database using SQOOP or a Simple CSV file. HDFS is used to store data. Hive is used for interacting with this data. Apache Spark's inbuilt Machine Learning library MLlib is used for machine learning algorithms such as k-means Clustering. 
Hadoop is used in standalone mode or pseudo-distributed mode.  
![](https://github.com/ghosh17/Predictive-Analysis/blob/master/Architecture.png)
Fig1: Here is a model of the Architeccture.
--------------------------------------------------------------------------------------------------------------------------
![](https://github.com/ghosh17/Predictive-Analysis/blob/master/Data-Collection.png)
Fig2: This is an example of datasources from which data is derived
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
## bash_profile messed up
* If you are new to a all this and end up messing up your bash_profile. By that I mean you give an incorrect path for JAVA etc -
PATH=/usr/bin:/bin:/usr/sbin:/sbin:/usr/local/bin:/usr/X11/bin
http://apple.stackexchange.com/questions/22859/bash-ls-command-not-found
http://hortonworks.com/hadoop-tutorial/using-commandline-manage-files-hdfs/
http://hortonworks.com/hadoop-tutorial/using-commandline-manage-files-hdfs/


# Hints
* When configuring Hive don't Waste your time on Derby.

