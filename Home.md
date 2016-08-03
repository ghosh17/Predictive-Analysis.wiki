Welcome to the Predictive-Analysis wiki!
# Basic Introduction
Predictive analysis is the method of predictive future events based on historical data. We compare attributed and segregate data into cluster. Then when we get unknown data we predict we try and predict which one of these segregated clusters this data will go into based on it's attributes. 

# Introduction
Big Data and Machine Learning Platform for Predictive Maintenance to minimize downtown in Manufacturing. Data Can be imported from a RDBMS database using SQOOP or a Simple CSV file. HDFS is used to store data. Hive is used for interacting with this data. Apache Spark's inbuilt Machine Learning library MLlib is used for machine learning algorithms such as k-means Clustering. 
Hadoop is used in standalone mode or pseudo-distributed mode.  

**Fig1: Here is a model of the Architeccture.**
![](https://github.com/ghosh17/Predictive-Analysis/blob/master/Architecture.png)





**Fig2: This is an example of datasources from which data is derived**
![](https://github.com/ghosh17/Predictive-Analysis/blob/master/Data-Collection.png)

# Version
Hadoop 2.7.2
Spark 1.6.2
Hive 2.1.0
Sqoop 1.4.6


# Basic Idea
We want to find out similarities between different data. This similarity is based on multiple attributes. 
Say, we are producing cars. We have information ranging from the design of the product to manufacturing information to quality to field data. Now each car manufactured. See figure 2. Each car will produce different data for these individual components. Consider them attributes. Now we want to run clustering to segregate the data into groups. As an example say we select k = 3, this means we will create 3 groups. The assumption is that cars that perform well have similar attributes, which further assumes we have a lot of data to go about this assumption. Large amounts of data does a good job of taking care of outlying points. So now we have three groups one for good, one for average and one for problematic cars. In other words, we train our algorithm on this data. cool!
Now we are manufacturing a new car. It goes through all the stages of a car in the making, continuously collecting data. Now we predict to see where our car will fall in this cluster. Will it be a good, average or a problematic car. Say it's problematic, using the above logic we can further predict what the problems might be in order to fix them.


# Clustering
 I used clustering and not a eigenvector centrality algorithm like pagerank because it doesn't have direct relations between data. In other words there are no edges.
 1. Here's how Clustering works
* Think of it as points in space or nodes in space.
* Randomly add k centroids. compute distance of all the other points from this point  and determine the clusters.
* Now recalculate centroid center and see which points fit into the cluster now.
* Keep doing this till the clusters don't change anymore.

 2. Agglomerative clustering-
* Initially, treat all data-points as cluster
![](https://github.com/ghosh17/Predictive-Analysis/blob/master/cluster_agg.png)
* Here we have 5 clusters {A,B}, {C}, {D}, {E.F.G} and {H}. Which means the selected value for k in this case was k=5.
* As we increase or decrease the value of k the number of clusters increases or decreases respectively.

# Error Handling 
## If Datanode doesn't startup
* Shut Down all hadoop processes. `stop-hadoop.sh`
* `rm -Rf hadoop-username`
* `./bin/hadoop namenode -format`

## bash_profile error and nothing works in terminal
If you are new to a all this and end up messing up your bash_profile. You can't edit anything, can't recompile the corrected bash_profile, etc. This probably means you gave an incorrect path for JAVA etc -
`PATH=/usr/bin:/bin:/usr/sbin:/sbin:/usr/local/bin:/usr/X11/bin`
http://apple.stackexchange.com/questions/22859/bash-ls-command-not-found
http://hortonworks.com/hadoop-tutorial/using-commandline-manage-files-hdfs/
http://hortonworks.com/hadoop-tutorial/using-commandline-manage-files-hdfs/

#Hadoop Corrupt Files
hdfs fsck / -delete


# Tips
* When configuring Hive don't Waste your time on Derby.
* Make sure mapreduce works. Test extensively. We aren't directly interacting with MapRed but it's required by almost everything that interacts with hadoop. 
* Common Hadoop mistake 2: Make sure your datanode is up. 
` hadoop dfsadmin -report`