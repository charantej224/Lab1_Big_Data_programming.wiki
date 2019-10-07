# **Team ID : 5** 

**# Members :**
**Charan Tej Thota - 26 |** 
**Prudhvi Reddy Malkapuram - 18 |**
**Sai Bhavani Nikitha - 21**

### **LAB 1 - Q1:**
1.** Facebook Mutual Friends :** Facebook  has  a  list  of  friends  (note  that  friends  are  a  bi-directional thing on Facebook. If I'm your friend, you're mine). They also have lots of disk space and  they  serve  hundreds  of  millions  of  requests every  day.  They've  decided  to  pre-compute calculations  when  they  can  to  reduce  the  processing  time  of  requests.  One  common  processing request  is  the  "You  and  Joe  have  230  friends  in  common"  feature.  When  you  visit  someone's profile, you see a list of friends that you have in common. We're going to use MapReduce so that we can calculate everyone's common friends once a day and store those results. Later on it's just a quick lookup. We've got lots of disk, it's cheap.

2.** Youtube Dataset : **Implement MapReducealgorithm to perform analysis on Youtube dataset.Using dataset perform some Analysis and draw out some insights like what are the top 10 rated videos on YouTube, who uploaded the most number of videos.

Approaches/Methods:

**Usecase-1**: Assume the friends are stored as Person -> [List of Friends], our friends list is then

A -> B C D

B -> A C D E

C -> A B D E

D -> A B C E

E -> A B C D

After Mapper Application  
A B -> B C D  
A C -> B C D  
A D -> B C D  

A B -> A C D E  
B C -> A C D E  
B D -> A C D E  
B E -> A C D E  

A C -> A B D E  
B C -> A B D E  
C D -> A B D E  
C E -> A B D E  

A D -> A B C E  
B D -> A B C E  
C D -> A B C E  
D E -> A B C E  

A E -> A B C D  
B E -> A B C D  
C E -> A B C D  
D E -> A B C D  


The result after reduction is:

(A B) -> (C D)  
(A C) -> (B D)  
(A D) -> (B C)  
(B C) -> (A D E)  
(B D) -> (A C E)  
(B E) -> (C D)  
(C D) -> (A B E)  
(C E) -> (B D)  
(D E) -> (B C)  

When C visits E's profile, we can quickly look up (C E) and see that they have three friends in common, (B D).

**Implementing Hadoop Map Reduce as shown in the below diagram:**

![](https://github.com/charantej224/Lab1_Big_Data_programming/blob/master/Documentation/Q1%20Hadoop/Map%20Reduce%20-%20Facebook%20Friends/new%20Map-Reduce.JPG)

**Mapper:**

Made a mapper class as demonstrated as follows. Each line of the info record is divided based on "tab". The first part is the one with friends i.e the base user and the second part represents the list of friends which are separated by "," hence partitions=2.

**Reducer:**

In the reducer part, the data is processed in the key and value pairs i.e base user and list of friends which is reduced to find the user and their mutual friends. Hadoop map reduce is very efficient in finding the common/mutual friends of two users when their list of friends are grouped together and filtered using reduce operation. A main method which is used to set mapper and reducer class which takes the input and produces the output.

**Input :**

![](https://github.com/charantej224/Lab1_Big_Data_programming/blob/master/Documentation/Q1%20Hadoop/Map%20Reduce%20-%20Facebook%20Friends/Facebook%20main%20class.PNG)

![](https://github.com/charantej224/Lab1_Big_Data_programming/blob/master/Documentation/Q1%20Hadoop/Map%20Reduce%20-%20Facebook%20Friends/Facebook%20friends%20Mapper.PNG)

![](https://github.com/charantej224/Lab1_Big_Data_programming/blob/master/Documentation/Q1%20Hadoop/Map%20Reduce%20-%20Facebook%20Friends/Facebook%20Reduce.PNG)

**Output :**

![](https://github.com/charantej224/Lab1_Big_Data_programming/blob/master/Documentation/Q1%20Hadoop/Map%20Reduce%20-%20Facebook%20Friends/Facebook%20Output.PNG)

**Usecase-2**: Implement MapReducealgorithm to perform analysis on Youtube dataset

**Input Youtube Movies Categories :**

![](https://github.com/charantej224/Lab1_Big_Data_programming/blob/master/Documentation/Q1%20Hadoop/Map%20Reduce%20-%20Youtube/Youtube%20Movies%20Main.PNG)

![](https://github.com/charantej224/Lab1_Big_Data_programming/blob/master/Documentation/Q1%20Hadoop/Map%20Reduce%20-%20Youtube/Youtube%20Movies%20Mapper.PNG)

![](https://github.com/charantej224/Lab1_Big_Data_programming/blob/master/Documentation/Q1%20Hadoop/Map%20Reduce%20-%20Youtube/Youtube%20Movies%20Reducer.PNG)

**Output Youtube Movies Categories :**

![](https://github.com/charantej224/Lab1_Big_Data_programming/blob/master/Documentation/Q1%20Hadoop/Map%20Reduce%20-%20Youtube/Youtube%20Category%20Output.PNG)

**Input Youtube Movies Ratings:**

![](https://github.com/charantej224/Lab1_Big_Data_programming/blob/master/Documentation/Q1%20Hadoop/Map%20Reduce%20-%20Youtube/Youtube%20Java%20Rating%20Main.PNG)

![](https://github.com/charantej224/Lab1_Big_Data_programming/blob/master/Documentation/Q1%20Hadoop/Map%20Reduce%20-%20Youtube/Youtube%20Java%20Rating%20Mapper.PNG)

![](https://github.com/charantej224/Lab1_Big_Data_programming/blob/master/Documentation/Q1%20Hadoop/Map%20Reduce%20-%20Youtube/Youtube%20Java%20Rating%20Reducer.PNG)

**Output Youtube Movies Ratings:**

![](https://github.com/charantej224/Lab1_Big_Data_programming/blob/master/Documentation/Q1%20Hadoop/Map%20Reduce%20-%20Youtube/Youtube%20Youtube%20Rating%20Output.PNG)

# ** USE CASE - 2:**

* Create a Hive Table including Complex Data Typesb.Usebuilt-in functions in your queriesc.
* Perform   10   intuitive   questions   in   Dataset   (e.g.:   pattern   recognition,   topic discussion, most important terms, etc.). 
* Use your innovation to think out of box.

## **HIVE - **
Apache Hive is an open source data warehouse software for reading, writing and managing large data set files that are stored directly in either the Apache Hadoop Distributed File System (HDFS) or other data storage systems such as Apache HBase. Hive enables SQL developers to write Hive Query Language (HQL) statements that are similar to standard SQL statements for data query and analysis.  It is designed to make MapReduce programming easier because you don’t have to know and write lengthy Java code. Instead, you can write queries more simply in HQL, and Hive can then create the map and reduce the functions.

* ### First describing the given table - 

![](https://github.com/charantej224/Lab1_Big_Data_programming/blob/master/Documentation/Q2%20Hive/Desc%20Table.PNG)

* ### Formatting the struct based fields using the java code - 

![](https://github.com/charantej224/Lab1_Big_Data_programming/blob/master/Documentation/Q2%20Hive/Formatting%20to%20struct%20based%20fields.PNG)

* **HIVE Query 1 -**

![](https://github.com/charantej224/Lab1_Big_Data_programming/blob/master/Documentation/Q2%20Hive/Hive%20Query%201%20Output.PNG)

* **HIVE Query 2 -**

![](https://github.com/charantej224/Lab1_Big_Data_programming/blob/master/Documentation/Q2%20Hive/Hive%20Query%202%20Output.PNG)

* **HIVE Query 3 -**

![](https://github.com/charantej224/Lab1_Big_Data_programming/blob/master/Documentation/Q2%20Hive/Hive%20Query%203%20Output.PNG)

* **HIVE Query 4 -**

![](https://github.com/charantej224/Lab1_Big_Data_programming/blob/master/Documentation/Q2%20Hive/Hive%20Query%204%20Output.PNG)

* **HIVE Query 5 -**

![](https://github.com/charantej224/Lab1_Big_Data_programming/blob/master/Documentation/Q2%20Hive/Hive%20Query%205%20Output.PNG)

* **HIVE Query 6 -**

![](https://github.com/charantej224/Lab1_Big_Data_programming/blob/master/Documentation/Q2%20Hive/Hive%20Query%206%20Output.PNG)

* **HIVE Query 7 -**

![](https://github.com/charantej224/Lab1_Big_Data_programming/blob/master/Documentation/Q2%20Hive/Hive%20Query%207%20Output.PNG)

* **HIVE Query 8 -**

![](https://github.com/charantej224/Lab1_Big_Data_programming/blob/master/Documentation/Q2%20Hive/Hive%20Query%208%20Output.PNG)

* **HIVE Query 9 -**

![](https://github.com/charantej224/Lab1_Big_Data_programming/blob/master/Documentation/Q2%20Hive/Hive%20Query%209%20Output.PNG)

* **HIVE Query 10 -**

![](https://github.com/charantej224/Lab1_Big_Data_programming/blob/master/Documentation/Q2%20Hive/Hive%20Query%2010%20Output.PNG)

# ** USE CASE - 3:**

* Create a Solr Collection including our own FieldTypesb.
* Perform   10   intuitive   questions   in   Dataset   (e.g.:   pattern   recognition,   topic discussion, most important terms, etc.). Use  your innovation to think out of box. 
* Implement atleast 5 nested queries among the 10. c.Record the time execution for the queries.

## **SOLR- **

Solr is used for full-text search and real-time indexing. Cores and collections are created, followed by running queries on the given datasets. These datasets are in CSV format and are loaded into Solr by performing modifications to schema.xml file.  
Execute below commands to generate and create instance directories  
* solrctl instancedir --generate  /tmp/episodes  
* solrctl instancedir --create episodes /tmp/episodes  
* solrctl collection --create episodes  

* gedit /tmp/episodes/conf/schema.xml  

**### modified Schema File **
The schema file has been modified so as to make it compatible with the given data.

To Reload Changed Schema:-  
* solrctl instancedir --update episodes /tmp/episodes  (the above commands configuration in zookeeper server)  
* solrctl collection --reload episodes  

![](https://github.com/charantej224/Lab1_Big_Data_programming/blob/master/Documentation/Q3%20Solar/Modified%20Schema%20field.PNG)

**### Replacing the Schema File **

![](https://github.com/charantej224/Lab1_Big_Data_programming/blob/master/Documentation/Q3%20Solar/Solar%20Schema%20Replacement.PNG)

**### Pasting the CSV data in SOLR **

![](https://github.com/charantej224/Lab1_Big_Data_programming/blob/master/Documentation/Q3%20Solar/1.JPG)

* **SOLR Query 1 -**

![](https://github.com/charantej224/Lab1_Big_Data_programming/blob/master/Documentation/Q3%20Solar/2.JPG)

* **SOLR Query 2 -**

![](https://github.com/charantej224/Lab1_Big_Data_programming/blob/master/Documentation/Q3%20Solar/3.JPG)

* **SOLR Query 3 -**

![](https://github.com/charantej224/Lab1_Big_Data_programming/blob/master/Documentation/Q3%20Solar/4.JPG)

* **SOLR Query 4 -**

![](https://github.com/charantej224/Lab1_Big_Data_programming/blob/master/Documentation/Q3%20Solar/5.JPG)

* **SOLR Query 5 -**

![](https://github.com/charantej224/Lab1_Big_Data_programming/blob/master/Documentation/Q3%20Solar/6_1.JPG)

![](https://github.com/charantej224/Lab1_Big_Data_programming/blob/master/Documentation/Q3%20Solar/6_2.JPG)

* **SOLR Query 6 -**

![](https://github.com/charantej224/Lab1_Big_Data_programming/blob/master/Documentation/Q3%20Solar/7.JPG)

* **SOLR Query 7 -**

![](https://github.com/charantej224/Lab1_Big_Data_programming/blob/master/Documentation/Q3%20Solar/8.JPG)

* **SOLR Query 8 -**

![](https://github.com/charantej224/Lab1_Big_Data_programming/blob/master/Documentation/Q3%20Solar/9.JPG)

* **SOLR Query 9 -**

![](https://github.com/charantej224/Lab1_Big_Data_programming/blob/master/Documentation/Q3%20Solar/10.JPG)

* **SOLR Query 10 -**

![](https://github.com/charantej224/Lab1_Big_Data_programming/blob/master/Documentation/Q3%20Solar/11.JPG)

Configurations

Hadoop Configurations

1.create the project and add the JAR files to it using the following steps:

*create new java project > Add external libraries> usr> lib> hadoop>(All hadoop libraries)

*Add external libraries> usr> lib> hadoop>client>(All hadoop libraries)>finish.

2.Export the project as a jar file using the following steps:

*RightClick on projectName>Export>java>jar file>browse>finish.

Hive Configurations

3.Launch Cloudera Manager Express using the command in terminal "/sudo/home/cloudera/cloudera-manager --Express --force"

4.Open Cloudera manager from the web browser and start all the services.(Check for the green circles behind all services)

5.start writing HIVE commands.

SOLR Configurations

6.To generate a template instance directory, run the following command:

solrctl instancedir --generate

After you completing the configuration, you can make it available to Solr by running the following command, which uploads the contents of the instance directory to Zoo-Keeper:
solrctl instancedir --create <collection_name>

8.Create a collection using the following command:

$ solrctl collection --create <collection_name>

##** Limitations:**

**Hive:**

* Query Manipulations are not flexible using hive.

* Nulls and NULL values handling is complicated

**SOLR:**

* Reconfiguration if the master is lost.

* Complicated load balance and management.

* Cloudera Search supports one instance of the Apache Solr service on each host in a cluster. Using multiple Solr instances on a host is not supported.

### Contributions: ( Numbers are according to the Queries in question )

**Charan Tej Thota - 26 :**

Problem 1 : Mapper and reducer part of MutualFriend task
Problem 2 : Mapper and reducer part of and youtube Data - Categorical Data
Problem 3 : Hive: 1,4,6
Problem 3 : solr: 7,8

**Prudhvi Reddy Malkapuram - 18 :**  
Problem 1 : Main in Facebook mutual friends
Problem 2 : Mapper part of and youtube Data - Top rated - Mapper,Main
Problem 3 : Hive: 2,3,5
Problem 3 : solr: 1,2,3,4

**Sai Bhavani Nikitha - 21:**  
Problem 2 : Main Class part of and youtube Data - Categorical Data
Problem 2 : Reducer part of and youtube Data  - Top rated
Problem 3 : Hive: 7,8,9,10
Problem 3 : solr: 5,6,9,10

## References -

* [Map Reduce](https://hadoop.apache.org/docs/r1.2.1/mapred_tutorial.html)

* [Hive](https://hive.apache.org/)

* [Solr](https://lucene.apache.org/solr/guide/6_6/the-standard-query-parser.html)