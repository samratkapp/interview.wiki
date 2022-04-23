**Introduction to MongoDB**
When dealing with data, there are two types of data as we know – (i) structured data and (ii) unstructured data. Structured data is usually stored in a tabular form whereas unstructured data is not. To manage huge sets of unstructured data like log or IoT data, a NoSQL database is used.

**Now, what is MongoDB?**

MongoDB is an open-source NoSQL database written in C++ language. It uses JSON-like documents with optional schemas. 
It provides easy scalability and is a cross-platform, document-oriented database.
MongoDB works on the concept of Collection and Document.
It combines the ability to scale out with features such as secondary indexes, range queries, sorting, aggregations, and geospatial indexes.
MongoDB is developed by MongoDB Inc. and licensed under the Server Side Public License (SSPL).

## **MongoDB Q/A** 
1. **What is MongoDB?**
MongoDB is an open-source NoSQL database written in C++ language. It uses JSON-like documents with optional schemas. 
It provides easy scalability and is a cross-platform, document-oriented database.
MongoDB works on the concept of Collection and Document.
It combines the ability to scale out with features such as secondary indexes, range queries, sorting, aggregations, and geospatial indexes.
MongoDB is developed by MongoDB Inc. and licensed under the Server Side Public License (SSPL).

2.** What is “Namespace” in MongoDB?**
MongoDB stores BSON (Binary Interchange and Structure Object Notation) objects in the collection. The concatenation of the collection name and database name is called a namespace.
3. While creating Schema in MongoDB what are the points need to be taken in consideration?

**Points need to be taken in consideration are : **
* Design your schema according to user requirements
* Combine objects into one document if you use them together. Otherwise, separate them
* Do joins while write, and not when it is on read
* For most frequent use cases optimize your schema
* Do complex aggregation in the schema

4. How can you see the connection used by Mongos?
To see the connection used by Mongos use db_adminCommand (“connPoolStats”);
  
5) Explain what is a replica set?

A replica set is a group of mongo instances that host the same data set. In replica set, one node is primary, and another is secondary. From primary to the secondary node all data replicates.

6) How replication works in MongoDB?

Across multiple servers, the process of synchronizing data is known as replication. It provides redundancy and increase data availability with multiple copies of data on different database server. Replication helps in protecting the database from the loss of a single server.

7) While creating Schema in MongoDB what are the points need to be taken in consideration?

Points need to be taken in consideration are

Design your schema according to user requirements
Combine objects into one document if you use them together. Otherwise, separate them
Do joins while write, and not when it is on read
For most frequent use cases optimize your schema
Do complex aggregation in the schema
11) To do safe backups what is the feature in MongoDB that you can use?
Journaling is the feature in MongoDB that you can use to do safe backups.

8) What is the syntax to create a collection and to drop a collection in MongoDB?
Syntax to create collection in MongoDB is db.createCollection(name,options)
Syntax to drop collection in MongoDB is db.collection.drop()
9) Explain what is the role of profiler in MongoDB?

MongoDB database profiler shows performance characteristics of each operation against the database. You can find queries using the profiler that are slower than they should be.

10) Explain can you move old files in the moveChunk directory?

Yes, it is possible to move old files in the moveChunk directory, during normal shard balancing operations these files are made as backups and can be deleted once the operations are done.
12) Mention what is Objecld composed of?

Objectld is composed of

Timestamp
Client machine ID
Client process ID
3 byte incremented counter

13) Mention what is the command syntax for inserting a document?

For inserting a document command syntax is database.collection.insert (document).

14) Mention how you can inspect the source code of a function?

To inspect a source code of a function, without any parentheses, the function must be invoked.

15) What is the command syntax that tells you whether you are on the master server or not? And how many master does MongoDB allow?

Command syntax Db.isMaster() will tell you whether you are on the master server or not. MongoDB allows only one master server, while couchDB allows multiple masters.
16) Mention the command syntax that is used to view Mongo is using the link?
The command syntax that is used to view mongo is using the link is db._adminCommand(“connPoolStats.”)

17) Explain what are indexes in MongoDB?

Indexes are special structures in MongoDB, which stores a small portion of the data set in an easy to traverse form. Ordered by the value of the field specified in the index, the index stores the value of a specific field or set of fields.

18) Mention what is the basic syntax to use index in MongoDB?

The basic syntax to use in MongoDB is >db.COLLECTION_NAME.ensureIndex ( {KEY:1} ). In here the key is the the name of the COLUMN (or KEY:VALUE pair) which is present in the documents.

19) Explain what is GridFS in MongoDB?

For storing and retrieving large files such as images, video files and audio files GridFS is used. By default, it uses two files fs.files and fs.chunks to store the file’s metadata and the chunks.

20) What are alternatives to MongoDB?

Cassandra, CouchDB, Redis, Riak, Hbase are a few good alternatives.

------------------------------------------------------
1. What are some of the advantages of MongoDB?
Some advantages of MongoDB are as follows:

MongoDB supports field, range-based, string pattern matching type queries. for searching the data in the database 
MongoDB support primary and secondary index on any fields
MongoDB basically uses JavaScript objects in place of procedures
MongoDB uses a dynamic database schema
MongoDB is very easy to scale up or down
MongoDB has inbuilt support for data partitioning (Sharding).
2. What is a Document in MongoDB?
A Document in MongoDB is an ordered set of keys with associated values. It is represented by a map, hash, or dictionary. In JavaScript, documents are represented as objects:
{"greeting" : "Hello world!"}

Complex documents will contain multiple key/value pairs:
{"greeting" : "Hello world!", "views" : 3}

3. What is a Collection in MongoDB?
A collection in MongoDB is a group of documents. If a document is the MongoDB analog of a row in a relational database, then a collection can be thought of as the analog to a table.
Documents within a single collection can have any number of different “shapes.”, i.e. collections have dynamic schemas. 
For example, both of the following documents could be stored in a single collection:

{"greeting" : "Hello world!", "views": 3}
{"signoff": "Good bye"}

4. What are Databases in MongoDB?
MongoDB groups collections into databases. MongoDB can host several databases, each grouping together collections. 
Some reserved database names are as follows:
admin
local
config

5. What is the Mongo Shell?
It is a JavaScript shell that allows interaction with a MongoDB instance from the command line. With that one can perform administrative functions, inspecting an instance, or exploring MongoDB. 

To start the shell, run the mongo executable:

$ mongod
$ mongo
MongoDB shell version: 4.2.0
connecting to: test
>
The shell is a full-featured JavaScript interpreter, capable of running arbitrary JavaScript programs. Let’s see how basic math works on this:

> x = 100;
200
> x / 5;
20
6. How does Scale-Out occur in MongoDB?
The document-oriented data model of MongoDB makes it easier to split data across multiple servers. Balancing and loading data across a cluster is done by MongoDB. It then redistributes documents automatically.

The mongos acts as a query router, providing an interface between client applications and the sharded cluster.

Config servers store metadata and configuration settings for the cluster. MongoDB uses the config servers to manage distributed locks. Each sharded cluster must have its own config servers. 


7. What are some features of MongoDB?
Indexing: It supports generic secondary indexes and provides unique, compound, geospatial, and full-text indexing capabilities as well.
Aggregation: It provides an aggregation framework based on the concept of data processing pipelines.
Special collection and index types: It supports time-to-live (TTL) collections for data that should expire at a certain time
File storage: It supports an easy-to-use protocol for storing large files and file metadata.
Sharding: Sharding is the process of splitting data up across machines.
8. How to add data in MongoDB?
The basic method for adding data to MongoDB is “inserts”. To insert a single document, use the collection’s insertOne method:

> db.books.insertOne({"title" : "Start With Why"})
For inserting multiple documents into a collection, we use insertMany. This method enables passing an array of documents to the database.

9. How do you Update a Document?
Once a document is stored in the database, it can be changed using one of several update methods: updateOne, updateMany, and replaceOne. updateOne and updateMany each takes a filter document as their first parameter and a modifier document, which describes changes to make, as the second parameter. replaceOne also takes a filter as the first parameter, but as the second parameter replaceOne expects a document with which it will replace the document matching the filter.

For example, in order to replace a document:

{
   "_id" : ObjectId("4b2b9f67a1f631733d917a7a"),
   "name" : "alice",
   "friends" : 24,
   "enemies" : 2
}
10. How do you Delete a Document?
The CRUD API in MongoDB provides deleteOne and deleteMany for this purpose. Both of these methods take a filter document as their first parameter. The filter specifies a set of criteria to match against in removing documents.

For example:
> db.books.deleteOne({"_id" : 3})

11. How to perform queries in MongoDB?
The find method is used to perform queries in MongoDB. Querying returns a subset of documents in a collection, from no documents at all to the entire collection. Which documents get returned is determined by the first argument to find, which is a document specifying the query criteria.

Example:
> db.users.find({"age" : 24})

12. What are the data types in MongoDB?
MongoDB supports a wide range of data types as values in documents. Documents in MongoDB are similar to objects in JavaScript. Along with JSON’s essential key/value–pair nature, MongoDB adds support for a number of additional data types. The common data types in MongoDB are:

Null
{"x" : null}
Boolean
{"x" : true}
Number
{"x" : 4}
String
{"x" : "foobar"}
Date
{"x" : new Date()}
Regular expression
{"x" : /foobar/i}
Array
{"x" : ["a", "b", "c"]}
Embedded document
{"x" : {"foo" : "bar"}}
Object ID
{"x" : ObjectId()}
Binary Data
Binary data is a string of arbitrary bytes.
Code
{"x" : function() { /* ... */ }}
13. When to use MongoDB?
You should use MongoDB when you are building internet and business applications that need to evolve quickly and scale elegantly. MongoDB is popular with developers of all kinds who are building scalable applications using agile methodologies.
MongoDB is a great choice if one needs to:

Support a rapid iterative development.
Scale to high levels of read and write traffic - MongoDB supports horizontal scaling through Sharding, distributing data across several machines, and facilitating high throughput operations with large sets of data.
Scale your data repository to a massive size.
Evolve the type of deployment as the business changes.
Store, manage and search data with text, geospatial, or time-series dimensions.
MongoDB Intermediate Interview Questions
14. How is Querying done in MongoDB?
The find method is used to perform queries in MongoDB. Querying returns a subset of documents in a collection, from no documents at all to the entire collection. Which documents get returned is determined by the first argument to find, which is a document specifying the query criteria.

For example: If we have a string we want to match, such as a "username" key with the value "alice", we use that key/value pair instead:

> db.users.find({"username" : "alice"})

15. Explain the term “Indexing” in MongoDB.
In MongoDB, indexes help in efficiently resolving queries. What an Index does is that it stores a small part of the data set in a form that is easy to traverse. The index stores the value of the specific field or set of fields, ordered by the value of the field as specified in the index. 
MongoDB’s indexes work almost identically to typical relational database indexes.

Indexes look at an ordered list with references to the content. These in turn allow MongoDB to query orders of magnitude faster. To create an index, use the createIndex collection method.

For example:

> db.users.find({"username": "user101"}).explain("executionStats")

Here, executionStats mode helps us understand the effect of using an index to satisfy queries.

16. What are Geospatial Indexes in MongoDB?
MongoDB has two types of geospatial indexes: 2dsphere and 2d. 2dsphere indexes work with spherical geometries that model the surface of the earth based on the WGS84 datum. This datum model the surface of the earth as an oblate spheroid, meaning that there is some flattening at the poles. Distance calculations using 2sphere indexes, therefore, take the shape of the earth into account and provide a more accurate treatment of distance between, for example, two cities, than do 2d indexes. Use 2d indexes for points stored on a two-dimensional plane.

2dsphere allows you to specify geometries for points, lines, and polygons in the GeoJSON format. A point is given by a two-element array, representing [longitude, latitude]:

{
   "name" : "New York City",
   "loc" : {
       "type" : "Point",
       "coordinates" : [50, 2]
   }
}
A line is given by an array of points:

{
   "name" : "Hudson River",
   "loc" : {
       "type" : "LineString",
       "coordinates" : [[0,1], [0,2], [1,2]]
   }
}
17. Explain the process of Sharding.
Sharding is the process of splitting data up across machines. We also use the term “partitioning” sometimes to describe this concept. We can store more data and handle more load without requiring larger or more powerful machines, by putting a subset of data on each machine.
In the figure below, RS0 and RS1 are shards. MongoDB’s sharding allows you to create a cluster of many machines (shards) and break up a collection across them, putting a subset of data on each shard. This allows your application to grow beyond the resource limits of a standalone server or replica set.
18. Explain the SET Modifier in MongoDB?
If the value of a field does not yet exist, the "$set" sets the value. This can be useful for updating schemas or adding user-defined keys.

Example:

> db.users.findOne()
{
   "_id" : ObjectId("4b253b067525f35f94b60a31"),
   "name" : "alice",
   "age" : 23,
   "sex" : "female",
   "location" : "India"
}
To add a field to this, we use “$set”:

> db.users.updateOne({"_id" : 
ObjectId("4b253b067525f35f94b60a31")},
... {"$set" : {"favorite book" : "Start with Why"}}) 
MongoDB Advanced Interview Questions
19. What do you mean by Transactions?
A transaction is a logical unit of processing in a database that includes one or more database operations, which can be read or write operations. Transactions provide a useful feature in MongoDB to ensure consistency.

MongoDB provides two APIs to use transactions. 

Core API: It is a similar syntax to relational databases (e.g., start_transaction and commit_transaction)
Call-back API: This is the recommended approach to using transactions. It starts a transaction, executes the specified operations, and commits (or aborts on the error). It also automatically incorporates error handling logic for "TransientTransactionError" and"UnknownTransactionCommitResult".
20. What are MongoDB Charts?
MongoDB Charts is a new, integrated tool in MongoDB for data visualization.

MongoDB Charts offers the best way to create visualizations using data from a MongoDB database.
It allows users to perform quick data representation from a database without writing code in a programming language such as Java or Python.

The two different implementations of MongoDB Charts are:

MongoDB Charts PaaS (Platform as a Service)
MongoDB Charts Server
21. What is the Aggregation Framework in MongoDB?
The aggregation framework is a set of analytics tools within MongoDB that allow you to do analytics on documents in one or more collections.
The aggregation framework is based on the concept of a pipeline. With an aggregation pipeline, we take input from a MongoDB collection and pass the documents from that collection through one or more stages, each of which performs a different operation on its inputs (See figure below). Each stage takes as input whatever the stage before it produced as output. The inputs and outputs for all stages are documents—a stream of documents.

22. Explain the concept of pipeline in the MongoDB aggregation framework.
An individual stage of an aggregation pipeline is a data processing unit. It takes in a stream of input documents one at a time, processes each document one at a time, and produces an output stream of documents one at a time (see figure below).


23. What is a Replica Set in MongoDB?
To keep identical copies of your data on multiple servers, we use replication. It is recommended for all production deployments. Use replication to keep your application running and your data safe, even if something happens to one or more of your servers.

Such replication can be created by a replica set with MongoDB. A replica set is a group of servers with one primary, the server taking writes, and multiple secondaries, servers that keep copies of the primary’s data. If the primary crashes, the secondaries can elect a new primary from amongst themselves.

24. Explain the Replication Architecture in MongoDB.
The following diagram depicts the architecture diagram of a simple replica set cluster with only three server nodes – one primary node and two secondary nodes:


In the preceding model, the PRIMARY database is the only active replica set member that receives write operations from database clients. The PRIMARY database saves data changes in the Oplog. Changes saved in the Oplog are sequential—that is, saved in the order that they are received and executed. 
The SECONDARY database is querying the PRIMARY database for new changes in the Oplog. If there are any changes, then Oplog entries are copied from PRIMARY to SECONDARY as soon as they are created on the PRIMARY node.
Then, the SECONDARY database applies changes from the Oplog to its own datafiles. Oplog entries are applied in the same order they were inserted in the log. As a result, datafiles on SECONDARY are kept in sync with changes on PRIMARY. 
Usually, SECONDARY databases copy data changes directly from PRIMARY. Sometimes a SECONDARY database can replicate data from another SECONDARY. This type of replication is called Chained Replication because it is a two-step replication process. Chained replication is useful in certain replication topologies, and it is enabled by default in MongoDB.
25. What are some utilities for backup and restore in MongoDB?
The mongo shell does not include functions for exporting, importing, backup, or restore. However, MongoDB has created methods for accomplishing this, so that no scripting work or complex GUIs are needed. For this, several utility scripts are provided that can be used to get data in or out of the database in bulk. These utility scripts are:

mongoimport
mongoexport
mongodump
mongorestore


-------------------------
1) What do you understand by NoSQL databases? Is MongoDB a NoSQL database? explain.
At the present time, the internet is loaded with big data, big users, big complexity etc. and also becoming more complex day by day. NoSQL is answer of all these problems, It is not a traditional database management system, not even a relational database management system (RDBMS). NoSQL stands for "Not Only SQL". NoSQL is a type of database that can handle and sort all type of unstructured, messy and complicated data. It is just a new way to think about the database.

Yes. MongoDB is a NoSQL database.

2) Which are the different languages supported by MongoDB?

MonggoDB provides official driver support for C, C++, C#, Java, Node.js, Perl, PHP, Python, Ruby, Scala, Go and Erlang.

You can use MongoDB with any of the above languages. There are some other community supported drivers too but the above mentioned ones are officially provided by MongoDB.



3) What are the different types of NoSQL databases? Give some example.

NoSQL database can be classified as 4 basic types:

Key value store NoSQL database
Document store NoSQL database
Column store NoSQL database
Graph base NoSQL databse
There are many NoSQL databases. MongoDB, Cassandra, CouchBD, Hypertable, Redis, Riak, Neo4j, HBASE, Couchbase, MemcacheDB, Voldemort, RevenDB etc. are the examples of NoSQL databases.

4) Is MongoDB better than other SQL databases? If yes then how?

MongoDB is better than other SQL databases because it allows a highly flexible and scalable document structure.

For example:

One data document in MongoDB can have five columns and the other one in the same collection can have ten columns.
MongoDB database are faster than SQL databases due to efficient indexing and storage techniques.
5) What type of DBMS is MongoDB?
MongoDB is a document oriented DBMS

6) What is the difference between MongoDB and MySQL?

Although MongoDB and MySQL both are free and open source databases, there is a lot of difference between them in the term of data representation, relationship, transaction, querying data, schema design and definition, performance speed, normalization and many more. To compare MySQL with MongoDB is like a comparison between Relational and Non-relational databases.

7) Why MongoDB is known as best NoSQL database?
MongoDb is the best NoSQL database because, it is:

Document Oriented


Rich Query language

High Performance

Highly Available

Easily Scalable

8) Does MongoDB support primary-key, foreign-key relationship?

No. By Default, MongoDB doesn't support primary key-foreign key relationship.


9) Can you achieve primary key - foreign key relationships in MongoDB?
We can achieve primary key-foreign key relationship by embedding one document inside another. For example: An address document can be embedded inside customer document.

10) Does MongoDB need a lot of RAM?
No. There is no need a lot of RAM to run MongoDB. It can be run even on a small amount of RAM because it dynamically allocates and de-allocates RAM according to the requirement of the processes.

11) Explain the structure of ObjectID in MongoDB.
ObjectID is a 12-byte BSON type. These are:
 
4 bytes value representing seconds
3 byte machine identifier
2 byte process id
3 byte counter
12) Is it true that MongoDB uses BSON to represent document structure?
Yes.

13) What are Indexes in MongoDB?

In MondoDB, Indexes are used to execute query efficiently. Without indexes, MongoDB must perform a collection scan, i.e. scan every document in a collection, to select those documents that match the query statement. If an appropriate index exists for a query, MongoDB can use the index to limit the number of documents it must inspect.

14) By default, which index is created by MongoDB for every collection?
By default, the_id collection is created for every collection by MongoDB.

15) What is a Namespace in MongoDB?
Namespace is a concatenation of the database name and the collection name. Collection, in which MongoDB stores BSON objects.

16) Can journaling features be used to perform safe hot backups?
   Yes.

17) Why does Profiler use in MongoDB?
MongoDB uses a database profiler to perform characteristics of each operation against the database. You can use a profiler to find queries and write operations

18) If you remove an object attribute, is it deleted from the database?
Yes, it be. Remove the attribute and then re-save() the object.

19) In which language MongoDB is written?
MongoDB is written and implemented in C++.

20) Does MongoDB need a lot space of Random Access Memory (RAM)?
No. MongoDB can be run on small free space of RAM.

21) What language you can use with MongoDB?
MongoDB client drivers supports all the popular programming languages so there is no issue of language, you can use any language that you want.

22) Does MongoDB database have tables for storing records?
No. Instead of tables, MongoDB uses "Collections" to store data.

23) Do the MongoDB databases have schema?
Yes. MongoDB databases have dynamic schema. There is no need to define the structure to create collections.

24) What is the method to configure the cache size in MongoDB?
MongoDB's cache is not configurable. Actually MongoDb uses all the free spaces on the system automatically by way of memory mapped files.

25) How to do Transaction/locking in MongoDB?
MongoDB doesn't use traditional locking or complex transaction with Rollback. MongoDB is designed to be light weighted, fast and predictable to its performance. It keeps transaction support simple to enhance performance.

26) Why 32 bit version of MongoDB are not preferred ?
Because MongoDB uses memory mapped files so when you run a 32-bit build of MongoDB, the total storage size of server is 2 GB. But when you run a 64-bit build of MongoDB, this provides virtually unlimited storage size. So 64-bit is preferred over 32-bit.

27) Is it possible to remove old files in the moveChunk directory?
Yes, These files can be deleted once the operations are done because these files are made as backups during normal shard balancing operation. This is a manual cleanup process and necessary to free up space.

28) What will have to do if a shard is down or slow and you do a query?
If a shard is down and you even do query then your query will be returned with an error unless you set a partial query option. But if a shard is slow them Mongos will wait for them till response.

29)Explain the covered query in MongoDB.
A query is called covered query if satisfies the following two conditions:

The fields used in the query are part of an index used in the query.
The fields returned in the results are in the same index.
30) What is the importance of covered query?
Covered query makes the execution of the query faster because indexes are stored in RAM or sequentially located on disk. It makes the execution of the query faster.

Covered query makes the fields are covered in the index itself, MongoDB can match the query condition as well as return the result fields using the same index without looking inside the documents.

31) What is sharding in MongoDB?
In MongoDB, Sharding is a procedure of storing data records across multiple machines. It is a MongoDB approach to meet the demands of data growth. It creates horizontal partition of data in a database or search engine. Each partition is referred as shard or database shard.

32) What is replica set in MongoDB?
A replica can be specified as a group of mongo instances that host the same data set. In a replica set, one node is primary, and another is secondary. All data is replicated from primary to secondary nodes.

33) What is primary and secondary replica set in MongoDB?
In MongoDB, primary nodes are the node that can accept write. These are also known as master nodes. The replication in MongoDB is single master so, only one node can accept write operations at a time.

Secondary nodes are known as slave nodes. These are read only nodes that replicate from the primary.

34) By default, which replica sets are used to write data?
By default, MongoDB writes data only to the primary replica set.

35) What is CRUD in MongoDB?
MongoDB supports following CRUD operations:

Create
Read
Update
Delete
36) In which format MongoDB represents document structure?
MongoDB uses BSON to represent document structures.

37) What will happen when you remove a document from database in MongoDB? Does MongoDB remove it from disk?
Yes. If you remove a document from database, MongoDB will remove it from disk too.

38) Why are MongoDB data files large in size?
MongoDB doesn't follow file system fragmentation and pre allocates data files to reserve space while setting up the server. That's why MongoDB data files are large in size.

39) What is a storage engine in MongoDB?
A storage engine is the part of a database that is used to manage how data is stored on disk.
For example: one storage engine might offer better performance for read-heavy workloads, and another might support a higher-throughput for write operations.

40) Which are the storage engines used by MongoDB?
MMAPv1 and WiredTiger are two storage engine used by MongoDB.

41) What is the usage of profiler in MongoDB?
A database profiler is used to collect data about MongoDB write operations, cursors, database commands on a running mongod instance. You can enable profiling on a per-database or per-instance basis.

The database profiler writes all the data it collects to the system. profile collection, which is a capped collection.

42) Is it possible to configure the cache size for MMAPv1 in MongoDB?
No. it is not possible to configure the cache size for MMAPv1 because MMAPv1 does not allow configuring the cache size.


43) How to configure the cache size for WiredTiger in MongoDB?
For the WiredTiger storage engine, you can specify the maximum size of the cache that WiredTiger will use for all data. This can be done using storage.wiredTiger.engineConfig.cacheSizeGB option.

44) How does MongoDB provide concurrency?

MongoDB uses reader-writer locks for concurrency. Reader-writer locks allow concurrent readers shared access to a resource, such as a database or collection, but give exclusive access to a single write operation.

45) What is the difference between MongoDB and Redis database?
Difference between MongoDB and Redis:

Redis is faster than MongoDB.
Redis has a key-value storage whereas MongoDB has a document type storage.
Redis is hard to code but MongoDB is easy.
For more information: click here

46) What is the difference between MongoDB and CouchDB?
Difference between MongoDB and CouchDB:

MongoDB is faster than CouchDB while CouchDB is safer than MongoDB.
Triggers are not available in MongoDB while triggers are available in CouchDB.
MongoDB serializes JSON data to BSON while CouchDB doesn't store data in JSON format.
For more information: click here

47) What is the difference between MongoDB and Cassandra?
Difference between MongoDB and Cassandra:

MongoDB is cross-platform document-oriented database system while Cassandra is high performance distributed database system.
MongoDB is written in C++ while Cassandra is written in Java.
MongoDB is easy to administer in the case of failure while Cassandra provides high availability with no single point of failure.
For more information: click here

48) Is there any need to create database command in MongoDB?
You don't need to create a database manually in MongoDB because it creates automatically when you save the value into the defined collection at first time.
--------------------------------------

RDBMS	MongoDB
Table	Collection
Row	Document
Column	Field
Table join	Embedded documents
A few prominent features of MongoDB are –

Cross-platform
Written in C++.
Secure and scalable
Schema-less database
Document-oriented
Supports high-availability and redundancy
Top MongoDB Interview Questions and Answers
Here you can start your 

Question: What is Mongo shell?
Answer: Mongo shell is a JavaScript interface to MongoDB that can be used to query and update data. It is interactive and can also be used to do administrative operations.

Question: How does MongoDB store data?
- Answer: Being document-based, MongoDB stores documents in BSON or Binary JavaScript Object notation which is the binary encoded format of JSON.

Question: What type of NoSQL database is MongoDB?
- Answer: It is a document database that contains documents having key-value pairs, key-array pairs, and nested documents.




Question: List out the important features of MongoDB.
- Answer: Important features of MongoDB are –

It is a schema-less database
No complex joins
Faster access to data because of the presence of the working set (internal memory)
Features like aggregation, sharding, and replication make it easy to use.
Cross-platform and document-based
Automatic fail-over and high-availability
Question: What are the data models in MongoDB?
- Answer: Data modeling depends on the structure of documents. In MongoDB,

Related data can be embedded in a single document structure (Embedded data model)
Through references from one document to another, the relationship between data is stored (Normalized data model)
Question: MongoDB is called a schema-less database. Is it true? How to create the schema in MongoDB?
- Answer: It would be more appropriate to say that MongoDB has dynamically typed schema because it relies on JSON which is a schema-free data structure. To create a schema, create and insert a document. Once a document is inserted, a corresponding collection will be created in the database.

Question: What is a namespace in MongoDB?
- Answer: A namespace is the concatenation of the database name and collection name. Example – students.the subject, where students are the database and subject, is the collection.


Question: How do you perform CRUD operations in MongoDB?
- Answer:
C – Create – db.collection.insert();
R – Read – db.collection.find();
U – Update – db.collection.update();
D – Delete – db.collection.remove({“fieldname” : ”value”});

Question: What are the differences between MySQL and MongoDB?
- Answer:
MySQL	MongoDB
Written in C and C++	Written in C++ and JavaScript
Follows RDBMS database structure	Document-based structure
Scaling is done vertically	Horizontal scaling
Rigidly defined data-structure, the schema is strict and should be defined in the beginning.	Dynamic and flexible schema creation of complex documents.
Uses a Structured Query language	The unstructured query language is used.
Uses Join to link data from two or more tables	There is no equivalent for JOIN.
Performance is slow with a large database with unstructured data.	Handles large unstructured data efficiently thereby giving a good performance.
Less suitable for a cloud-based environment	The best option for services that are cloud-based.
Question: How are constraints managed in MongoDB?
Answer: You can add document validator on the collections starting MongoDB 3.2. Unique indexes can also be created using db.collection.createIndex({“key” : 1} , );

Question: What is ObjectId? How is it structured?
Answer: ObjectId is a class which is the default primary key for the document in MongoDB. It is found in the _id field of the inserted document. It is a 12-byte BSON type generated using a default algorithm. The structure is –
A 4-byte value that represents seconds since Unix epoch
3-byte machine id
2-byte process id
3-bytes counter that starts with a random number

Question: What is BSON?
- Answer: BSON or binary JSON is the binary encoded format of JSON. It extends JSON and provides more data types and fields.

Question: How does MongoDB do indexing?
Answer: Indexing is done using ensureIndex() method. Syntax –

db.COLLECTION_NAME.ensureIndex()
Question: Name the default index created for a new collection.
Answer: Default index created for the new collection is _id

Question: What is sharding in MongoDB?
Answer: MongoDB meets the data growth using Sharding, which means sorting data records across various machines. Each shard is a replica set.

Question: What is a covered query and why is it important?
- Answer: In a covered query, all the fields used in the query have the index created. The results returned should also be part of the index. Due to this, MongoDB fetches the results without actually looking inside documents, thus saving time and increasing efficiency.

Question: What is replication and what are the primary and secondary replica sets?
- Answer: Replication means synchronizing the data across multiple servers. It increases data availability. If a single server is lost, data is still intact in the other servers.

Primary replica set – MongoDB writes data only to primary or master replica set.
Secondary replica set – secondary or slave nodes can accept only reads. They replicate from the primary.
Question: Name the 2 storage engines using MongoDB?
Answer: MMAPv1 and WiredTiger are the 2 storage engines used by MongoDB.

Question: How to create and drop a collection in MongoDB?
- Answer:
Create collection – db.createCollection();
Drop collection – db.collection.drop();
Question: What is journaling and how does it work?
Answer: MongoDB ensures data integrity by using an on-disk journal that is created for every write. In case of a server crash, the journal can be used to track the writes that were not written to the disk or data files.
Journal Mechanics in MongoDB

Question: How can you store images, videos and other large files in MongoDB?
- Answer: Large files are stored in MongoDB using the GridFS specification.

Question: Compare CouchDB and MongoDB.
- Answer:
CouchDB	MongoDB
The data model is document oriented i.e. JSON	Uses BSON which is an extension of JSON
Uses HTTP/REST for querying	Uses standard protocol over TCP/IP
Database has documents	The database contains collections and collections contain documents
Written in Erlang	Written in C++
Uses range queries and map/reduce	Uses object-based query language and map/reduce
Question: In what ways is MongoDB better than MySQL? Explain.
Answer: MongoDB has a flexible data model wherein the schema can be expanded based on business needs. Also, MongoDB is faster and can handle more data types to manage real-time applications better.

Question: What are the different index types in MongoDB?
- Answer:
Default – this is the _id that MongoDB creates
Single field – for indexing and sorting on a single field
Compound – for multiple fields
Multi-key – for indexing array data
Hashed – indexes the hashes of a field value
Geospatial – to query geospatial(location) data
Question: What is an ACID transaction? Does MongoDB support it?
- Answer: ACID stands for Atomicity, Consistency, Isolation, and Durability. The transaction manager ensures these attributes are taken care of. Yes, MongoDB version 4.0 supports ACID.


Question: Explain the role of profiler in MongoDB.
- Answer: A profiler is an in-built tool that finds out the slow and resource-intensive queries and provides query-level insights. You as a dba can analyze the queries. Profiler stores all the data in system.profile collection.

Question: How does MongoDB handle transactions and locks?
- Answer: MongoDB uses multi-granularity locking wherein operations can be locked at the global, database or collection level. It is up to the storage engines to implement the level of concurrency. For example, in WiredTiger, it is at document-level. For reads, there is a shared locking mode, while for write there is an exclusive locking mode.

 

Question: What is the command to list all the indexes in a collection?
- Answer: The command is db.collection.getIndexes();

Question: How does MongoDB do text search?
- Answer: Text search can be done using text index. Example –

db.collection_name.ensureIndex();
Question: What is the default interval to write updates to the disk?
- Answer: The default interval is 60 seconds.

Question: Explain aggregation in MongoDB.
- Answer: Aggregation groups values from different documents and performs operations on the data to return a single result. There are 3 ways in which MongoDB performs aggregation –

Aggregation pipeline
Map-reduce function
Single purpose aggregation methods
Question: State the difference between find() and limit() method.
- Answer: find() – displays only selected data rather than all the data of a document. For example, if your document has 4 fields but you want to show only one, set the required field as 1 and others as 0.

db.COLLECTION_NAME.find({},);
limit() – limit function limits the number of records fetched. For example, if you have 7 documents but want to display only the first 4 documents in a collection, use limit. Syntax –

db.COLLECTION_NAME.find().limit(NUMBER);
Question: How does concurrency affect primary replica set?

- Answer: When the collection changes are written to primary, MongoDB writes the same to a special collection in the local database, called the primary’s oplog. Hence, both the collection’s database and local database are locked.

Question: Give an example of insert, delete and update statement in MongoDB.

Insert	
db.books.insert({
 _id: ObjectId(7df74fd8902c),
 title: 'All about MongoDB', 
 description: 'Everything you need to know about MongoDB',
 by: 'Author1',
 url: 'http://www.blogsuthor1.com'
})
Delete	Remove a particular document -
 db.books.remove({'title':'All about MongoDB'})
Remove all the documents –

db.books.remove();
Update	To update values of an existing document –
db.books.update({'title':'All 
about MongoDB'},{$set:{'title':'MongoDB for dummies'}})
To replace an existing document with a new
one based on ObjectId –

db.books.save(
 {
 "_id" : ObjectId(5983548781331adf45ec5), "title":"MongoDB for dummies",
 "by":"Author2"
 }
)
Question: What have capped collections?
- Answer: Capped collections are fixed-size collection and insert and retrieve data based on insertion order. If a collection’s space is full, the oldest records will be overwritten by the new documents in the collection.


Question: Explain the purpose of map-reduce command in Mongo-DB.
- Answer: Map-reduce is a method of performing aggregation.

Map function emits key-value pair specified.
Reduce function combines the key value pair and returns the aggregation result.
Syntax –

db.collection.mapReduce( 
 function() {emit(key,value);}, 
 function(key, values) {return aggregatedResult}, { out: collection } 
</pre.
 ) 
Question: List some of the data types supported by MongoDB.
- Answer: Some data types are Numbers, String, Array, Binary data, Boolean, Date, Regular expressions, ObjectId, etc…

Question: How can applications access real-time data changes in MongoDB?
- Answer: Applications can access real-time data changes using Change streams which acts as a subscriber to all the collection operations like insert, delete and update.

Question: What are the commands to create a backup of the data and restore the data?
- Answer: Use the command mongodump to create a backup.


Use the command mongorestore [backup_path] to restore the data.

Question: Explain the difference between MongoDB and Cassandra?
- Answer:
Parameters	MongoDB	Cassandra
Structure of Data	Best database to use when there is no clear structure of the data, i.e. data is a mix of structured and unstructured.	Works for both unstructured and structured data, especially when the database is expected to grow dynamically.
Data Model	Has a rich and expressive data model, which is data-oriented. Any data structure can be easily represented.	Traditional model with rows and columns as in a table. Each column is of a specific type, which makes the structure organized.
Number of Master Nodes	There is only one master node in the cluster, which controls many slave nodes.	There are many master nodes in the cluster.
Secondary Indexes	It is easy to index any property because the secondary indexes are first-class constructs.	Secondary indexes are limited to single columns and have less flexibility.
Scalability	For data to be written in slave nodes, it has to pass through the single master node, so scalability is less.	Since there are many master nodes, data is present in multiple nodes. Hence, the scalability is high.
Aggregation Framework	Built-in aggregation framework.	No built-in aggregation framework.

Question: Can MongoDB Support foreign key constraints?
- Answer: No, MongoDB doesn’t support foreign key constraints. Because of the document structure, MongoDB provides flexible ways to define relationships.


Question: What are indexes in MongoDB?
- Answer: In MongoDB, indexes help to execute the queries efficiently. Indexes are special data structures that store part of the collection in a form easy to traverse. By default, MongoDB creates a permanent unique index on the _id field when a collection is created. It prevents duplicate documents in the database.

Question: What is a Storage Engine in MongoDB?
- Answer: It is a component of the database that manages how data is stored in the memory and disk both. MongoDB provides support for multiple storage engines that helps in better performance for different workloads. The default storage engine is WiredTiger (MongoDB3.2), which is well-suited for most workloads.

Question: Explain the working mechanism Journaling work in MongoDB?
- Answer: Journaling is used to recover information after the last checkpoint when MongoDB exits unexpectedly. The storage engine (WiredTiger) creates a journal record for each of the clients that initiated the write operation. If there is an update, a single journal record records the update operation as well as index modifications. Journal records are stored using in-memory buffering. Journal files are stored under the ‘journal’ directory created by MongoDB. Read more details.

Question: Is it possible to configure the cache size for MMAPv1?
- Answer: It is not possible to configure the cache size for MMAPv1. MongoDB uses all the free memory automatically through memory-mapped files.

Question: Explain GridFS in MongoDB?
- Answer: GridFS stores and retrieves large files like images, audio and video files etc. Although the limit to store a file is 16MB, GridFS can store files with size greater than that. GridFS breaks the file into chunks and stores each chunk as a different document of maximum size 255k. It uses two collections, fs.chunks and fs.files for storing chunks and metadata, respectively.


Question: Is it possible to run multiple Javascript operations in a MongoDB instance?
- Answer: Yes, we can run multiple JS operations in a MongoDB instance. Through the mongo shell instance, we can specify the name of the JavaScript file to be run on the server. The file can contain any number of JS operations.

Question: MongoDB is the best NoSQL Database? How and why?
- Answer: MongoDB is the most suitable NoSQL database for data analytics as well as web application development. It can help developers and data scientists get insights from the stored data, unlike Hadoop, which requires experts to analyze data.

MongoDB allows for efficient data manipulation and administration capabilities. The support for multiple JavaScript operations and Javascript-based MEAN stack add to the popularity of MongoDB. Sharding for horizontal scaling and aggregation framework to build pipelines made MongoDB fast and efficient and hence the best database to use.

Question: Explain the process of Transaction/Locking in MongoDB?
- Answer: MongoDB supports multi-granular locking with read and write locks.

There are three types of locking mechanisms possible in MongoDB:
Global level
Database level
Collection level
The implementation also depends on the individual storage engine. There are four modes of locking:

R(shared lock),
W(exclusive lock),
r(intent shared lock),
w(intent exclusive lock).
To read more, visit the official documentation page.

Question: Explain how MongoDB is different from RDBMS?
- Answer:
Parameters	RDBMS	MongoDB
Definition	It is a relational database management system.	It is a non-relational DB.
Working	Works on relationships between tables that use rows and columns.	Document oriented system using documents and fields.
Hierarchical Data Storage	Difficult to store hierarchical data.	In-built provision for storing hierarchical data
Scalability	Vertically scalable.	Vertically and horizontally scalable.
Performance	Performance increases with an increase in RAM capacity.	Performance increases with increase in processors.
Schema	Schema has to be pre-decided and designed, changes to the schema are difficult.	Dynamic creation and management of schema making the design flexible.
Support for Joins	Supports complex joins.	No support for joins.
Query Language	Uses SQL for querying the database.	BSON is used for database querying.
Support for Javascript	No support for JavaScript-based clients to query the database.	Provision for Javascript-based clients to query the database.
Question: Explain the procedure of starting the MongoDB server/ instance?
- Answer: To start a MongoDB instance, follow the steps as below:


First, open the command prompt and run mongod.exe.
Alternatively, you can move to the path where MongoDB is installed, for example, “C: MongoDB”
Navigate to the bin folder, locate the mongod.exe and double click the same to execute it.
You can also navigate to the required folder, for example, “C: MongoDB/bin” and type mongo to connect MongoDB through the shell.
Question: How do you refer to the current database in a statement? (by using db)
- Answer: Current database is referred to as ‘db’. Example – db.collection.find();

If you are looking for more no-SQL-database-based interview questions, here is a great course that will help you prepare well for MongoDB interviews: MongoDB Interviews Questions and Answers.

Usually, you would be asked many generic programming questions from the data structure and basic programming languages.
------------------------------------------
1) What is MongoDB?
- MongoDB is a cross-platform document-based database. Categorized as a NoSQL database, MongoDB avoids the conventional table-oriented relational database structure in support of the JSON-like documents with the dynamic schemas, making the data integration in specific kinds of applications quicker and simpler.
MongoDB was developed by a software company “10gen”, in October 2007 as an element of the planned platform as the service product. After that, the company was shifted to a freeware deployment model in 2009, providing sales assistance and other services.

2) What are the features of MongoDB?
- Following are the important features of MongoDB:

A compliant data model in the format of documents.
- Agile and extremely scalable database.
Quicker than traditional databases.
Demonstrative query language.
Related Article - MongoDB Tutorial
3)What type of NoSQL database MongoDB is?
- MongoDB is a document-oriented database. It stores the data in the form of the BSON structure-oriented databases. We store these documents in a collection.

MindMajix Logo
- Subscribe to explore the latest tech updates, career transformation tips, and much more.

YouTube Logo
Subscribe Now

4) Explain Namespace?
- A namespace is the series of the collection name and database name.
Basic MongoDB Interview Questions And Answers
5)Differentiate MongoDB and MySQL?
- Despite MySQL and MongoDB being freeware and open source databases, there are several differences between them in terms of a data relationship, transaction, performance speed, querying data, schema design, normalization, etc. Comparison between MongoDB and MySQL is similar to the comparison between Non-relational and Relational databases.
Related Article- MongoDB Vs MySQL

6) Explain about Indexes in MongoDB?
In MongoDB, we use Indexes for executing the queries efficiently; without using Indexes, MongoDB should carry out a collection scan, i.e., scan all the documents of a collection, for selecting the documents which match the query statement. If a suitable index is available for a query, MongoDB will use an index for restricting the number of documents it should examine.

7) Why MongoDB is the best NoSQL database?
MongoDB is the best NoSQL database due to the following features:

High Performance
High Availability
Easily Scalable
Rich Query Language
Document Oriented

8) Explain the significance of the covered query?
- A covered query makes the query implementation quicker as we store the indexes in the RAM or consecutively located on the disk. It makes query execution quicker. The covered query covers all the fields in the index, MongoDB matches the query condition along with returning the result fields.

9) What is a replica set?
- We can specify the replica as a set of the mongo instances which host a similar data set. In the replica set, one node will be primary, and another one will be secondary. We replicate all the data from the primary to the secondary nodes.

10) Differentiate MongoDB and Cassandra? 
- MongoDB	Cassandra
It is a cross-platform document-oriented database system	It is a high-performance distributed database system.
It is developed in C++	It is developed in Java
It is simple to administer in the failure case	It offers high availability

11) Explain the primary and secondary replica set?
- In MongoDB, primary nodes are the nodes that accept write. Primary nodes are also called master nodes. Replication in MongoDB is a single master. Therefore, only one node will accept the write operations at once.

12) Which languages can we use with MongoDB?
- At Present, MongoDB offers driver support to c++, java, PHP, Perl, Python, Go, Scala, Ruby.

13) Explain Storage Encryption?
- Storage encryption encodes all the MongoDB data over the storage or over the operating systems for assuring that only authenticated processes will access the safeguarded data.

14) Explain Primary and Secondary Replica Sets?
- Primary Replica Set receives all the write operations from the clients. Secondary replica sets replicate the primary replica sets and implement the operations for their datasets so that secondary datasets affect the primary datasets.

15) What is the importance of GridFS and Journaling?
- GridFS: We use GridFS to retrieve and store large files like images, videos, and audio files.
Journaling: We use Journaling for secure backups in MongoDB.
16) How to do locking or transactions in MongoDB?
- MongoDB does not use traditional locking with the reduction because it is high-speed, knowable, and light in the presentation. We can consider it as the MyISAM, MySQL auto entrust script. Through the simpler business sustain, we can enhance the performance, specifically in the structure with various servers.

17) How to do Journaling in MongoDB?
- We save the write operations in the memory while journaling is taking place. The on-disk journal files are dependable for the reason that journal writers are usual. In the DB path, MongoDB designs a journal subdirectory.

18) How does MongoDB provides concurrency?
- MongoDB utilizes the reader-writer locks, enabling concurrent readers to access any supply such as collection or database though it provides private access to individual writers.

19) Explain Sharding and Aggregation in MongoDB?
- Aggregation: Aggregations are the activities that handle the data records and give the record results.
Sharding: Sharding means storing the data on multiple machines.
20) What is the importance of profiler in MongoDB?
- MongoDB contains the database profiler that shows the performance characteristics of every operation against the database. Through the profiler, we can identify the queries that are slower than they should be and use this data to determine when we require an index.

21) Define Collection?
- The collection is a set of MongoDB documents.

22) Explain Aggregation Pipeline?
- The aggregation Pipeline acts as a framework to perform aggregation tasks. We use this pipeline for transforming the documents into aggregated results.

23) Explain MapReduce?
- MapReduce is a standard multi-phase data aggregation modality which we use to process the data quantities.

24) Explain Splitting?
- Splitting is the background process that we use to store chunks from increasing too large.

25) What is the purpose of the save() method?
 - We use the save() method for replacing the existing documents with new documents.

26) What is the use of MongoDB?
- Generally, we use MongoDB as the main data store for the operational requirements with live needs. Generally, MongoDB is suitable for 80% of the applications which we develop today. MongoDB is simple to operate and extent in ways that are tough if they are not possible with the relational databases.
MongoDB stands out in various use cases where the relational databases are not suitable, like applications with semi-structured, structured, along with the big scalability needs or the multi-datacenter deployments.
MongoDB cannot be suitable for some applications. For instance, applications that need complex transactions and scan-based applications that access huge subsets of the data largely cannot be suitable for MongoDB.
Some general uses of MongoDB comprise product catalogs, mobile apps, content management, real-time personalization, and applications providing individual views throughout several systems.
27) What is the purpose of the DB command?
- We use the “DB” command to get the name of the presently selected database.

28) What are the restrictions of the MongoDB 32-bit versions?
- When we run a 32-bit version of MongoDB, the total storage size of the server, containing indexes and data, is 2GB. Due to this reason, we will not deploy MongoDB to the production on the 32-bit machines. If we deploy a 64-bit version of MongoDB, there is no virtual restriction to the storage size. For the creation deployments, we strongly recommend 64-bit operating systems and builds.

29) When should we normalize the data in MongoDB?
- It relies on our objectives. Normalization provides an updated effective data representation. Denormalisation makes data reading effective. Generally, we utilize embedded data models when:

When we have “contains” relationships between the entities.
When we have one-to-many relationships between the entities. In the relationships, “many”  or the child documents display in the context of the parent documents.
Generally, we use normalized data models:

When embedding results in duplication of the data yet they will not give enough read performance advantages to prevail the duplication implications.
For representing more difficult many-to-many relationships.
For modeling the big hierarchical data sets.
30) How do we perform sorting and Explain Project in MongoDB?
- For finding any data in MongoDB, we use the find() method. The discovery () method returns the collection’s documents over which we invoked this method. We can use the “Where” clause in the MongoDB query in order to restrict the output by using MongoDB projection. Anytime we execute the find() method, MongoDB returns all the documents associated with a particular collection. 
db.<collection_name>.find({ }, {<key_Name>:<Flag to display>})
31) How can MongoDB simulate subquery or join?
- We have to find the best method for structuring the data in MongoDB for simulating what would be the simple subquery or join in SQL. For example, we have users and posts, with the users in one collection and posts in another collection. We have to find all the posts by the users whose city is “Hyderabad”.

32) Define oplog(operational log)?
- Operational log(oplog) is a special kind of limited collection that stores a rolling record of all the operations which change the data we store in our databases. Primarily, it applies all the database operations over the primary and, after that, records these operations on the oplog of the primary. After that, the secondary members replicate and apply the operations in the asynchronous process.

33) How do we create a database in MongoDB?
- When I want to create a database in MongoDB, I faced the following error:
 :~$mongo
MongoDB shell version:1.65
Connecting to: test
Error: Could not connect to the server
Exception: connect failed
The solution to the above error:
cd/var1/lib1/MongoDB
We remove the mongod. lock from the folder
Sudo start MongoDB
Mongo
34) What is the syntax of the skip() method?
- skip() method syntax is:
db.COLLECTION_NAME.find().limit(NUMBER).skip(NUMBER)

35) How do we delete everything from the MongoDB database?
- By using the following code, we can delete everything from the MongoDB database:

use [database];
db.dropDatabase();
Ruby code should be pretty similiar.
Also, from the command line:
mongo [Database] -eval "db.dropDatabase();"
use
[databaseName]
db.Drop+databasename();
drop colllection
use databaseName
db.collectionName.drop();

36) Which command we use for creating the backup of the database?
- We use the mongodump command for creating the database backup.

37) Which command we use for restoring the backup?
- We use mongorestore for restoring the backup.
38) Explain the importance of the dot notation?
- In MongoDB, we use dot notation for accessing the array elements and the fields of an embedded document.
39) What is the syntax of the limit() and sort() method?
- Syntax of the limit() method is:
>db.COLLECTION_NAME.find().limit(NUMBER)
 Syntax of the sort() method is:

>db.COLLECTION_NAME.find().sort({KEY:1})
40) What do you know about NoSQL databases? What are the various types of NoSQL databases?
- NoSQL refers to “Not Only SQL”. NoSQL is a kind of database that handles and sorts all kinds of structured, massive, and difficult data. It is a new method to think about databases. Kinds of NoSQL databases:
Key-Value
Graph
Column Oriented
Document Oriented
41) Which command we use for dropping a database?
- We use the “DB.drop database” command for dropping a database.
42) Explain MongoDB Projection
- In MongoDB, we use Projection for selecting only the required data. It will not select the complete data of a document.
43) Why do we use the pretty() method?
- We use the pretty() method for displaying the results in a formatted way.

44) How do we remove a document from the collection?
- By using the remove() method, we remove a document from the collection.

45) What are the points we should consider while creating a schema in MongoDB?
- We must consider the following points while creating a schema:
Designing the Scheme based on the user requirements.
Combining the objects into one document, if we have to use them jointly, or else, separate them.
Perform joins while on write, and not while it is on reading.
For most general application scenarios, maximize the schema.
Perform complex aggregations in the schema.
46) What does ObjectId contain?
- ObjectId contains the following:
Client machine ID
Client process ID
Byte incremented counter
Timestamp
47) How do we use the select * group by MongoDB aggregation?
- For instance, if we have to select all the attributes and groups by name throughout the records. For example:

{Name: George, x: 5, y: 3}
{Name: George, z: 9}
{Name: Rob, x: 12, y: 2}
We can do MongoDB aggregation as follows:

db.example.aggregate(
  {
    $group:{
      _id:'$name',
x: {$addToSet: "$x"    },
y: {$addToSet: "$y"    },
z: {$addToSet: "$z"    },
 }
}
)
48) Explain Vertical Scaling and Horizontal Scaling?
- Vertical Scaling: Vertical Scaling increases storage and CPU resources for expanding the capacity.
Horizontal Scaling: Horizontal Scaling splits the datasets and circulates the data over multiple shards or servers.
49) What are the elements of the Sharded Cluster?
Following are the elements of the Sharded Cluster:
Query routers
Shards
Config servers
50) What are the substitutes to MongoDB?
- Following are the substitutes to MongoDB:
Hbase
CouchDB
Cassandra
Redis
Riak
51) How can we old files in the moveChunk directory?
- In the course of general shard balancing operations, we make the old files as backups, and we can delete them when those operations are completed.

52) What is a Storage Engine?
- Storage Engine is a component of the database that is accountable to manage how we store on the disk. For instance, one storage engine may provide better performance for the read-heavy workloads, and another one may support a great throughput for the write operations.

53) Does MongoDB require plenty of RAM?
- No, MongoDB does not require plenty of RAM. It can run on a small amount of memory. MongoDB dynamically assigns and unassigns RAM according to the needs of other processes.
Advanced MongoDB Interview Questions And Answers

54) Differentiate MongoDB and CouchDB?
MongoDB 	CouchDB
MongoDB is quicker than CouchDB	CouchDB is more secure than MongoDB
Triggers do not exist in MongoDB.	Triggers exist in CouchDB
MongoDB serializes the JSON Data to the BSON	CouchDB does not store the data in JSON format

55) Explain Capped Collection?
- In MongoDB, the Capped collection is a special kind of collection. This indicates that in this collection, we can restrict the collection size. Syntax of Capped Collection is as follows:
db.createCollection(<collection_name>, {capped: Boolean, autoIndexId: Boolean, size: Number, max : Number})
In the Capped Collection syntax, we have the following fields:
Collection_Name: This field is the collection name that we create as the capped collection.
Capped: Capped is a boolean field; it is true if we create a capped collection. By default, its value is false.
auto indexed: It is a boolean flag which we use for auto-indexing. If this flag is true, indexes will be created automatically. If the flag is false, indexes will not be created automatically.
Size: Size is the parameter that represents the maximum amount of documents in bytes. It is the required field in the context of capped collections.
Max: Max is the parameter that represents the highest number of documents that permit the collection. 
56) How do we perform the Join operations in MongoDB?
- From MongoDB3.2, we can perform the Join operation. The new $lookup operator included with the aggregation pipeline is the same as the left outer join. Example:
{
   $lookup:
     {
       from: <collection to join>,
       localField: <field from the input documents>,
       foreignField: <field from the documents of the "from" collection>,
       as: <output array field>
     }
}
57) What are the storage engines used by MongoDB?
- WiredTiger and MMAPv1 are the two storage engines used by MongoDB.

58) How do we configure the cache size in MongoDB?
- In MongoDB, we cannot configure the cache. MongoDB utilizes the free spaces over the system automatically by using memory-mapped files.

59) How do we control the MongoDB Performance?
- We can control the MongoDB Performance by:
Locking the Performance
Identifying the number of connections
Database Profiling
Full-time Diagnostic Data Capture
60) What are the aggregate functions of MongoDB?
- Following are the aggregate functions of MongoDB:
AVG
Sum
Min
Max
First
Push
addTo Set
Last
61) What are the CRUD operations of MongoDB?
- Following are the CRUD operations of MongoDB:
Create-db.collection.insert();
Read-db.collection.find();
Update-db.collection.update();
Delete-db.collection.remove();
62) What are the datatypes of MongoDB?
- Following are the datatypes of MongoDB:
Integer
String
Boolean
Array
Double
Date
Timestamp
Regular Expression
63) Is it required to invoke “get last error” for making a write durable?
- No, it is not required to invoke “get last error”. The server acts as if it has been invoked. “get last error” enables us to acquire confirmation that a write operation is committed. You will get the confirmation, yet the durability and safety of the writer are independent.

64) What happens when the Shard is slow or down while querying?
- When the Shard is slow, the query returns an error until partial query options are fixed. When the shard is reacting slowly, MongoDB waits for it.

65) How do we use a primary key in MongoDB?
- “_id field” is reticent for a primary key in MongoDB. And it is a distinct value. If we do not set anything to the “_id”, it will systematically fill it with the “MongoDB Id Object”. Yet, we can store any distinct information in that field.

66) How do we see the connections utilized by MongoDB?
- For seeing the connections utilized by MongoDB, we use db_adminCommand(”connPoolStats”).

67) When a “moveChunk” fails, is it required to clean up partly moved docs?
-  No, it is not required to clean up the partly moved docs because chunk moves are deterministic and consistent. The move will try again, and when finished, data will be on the latest Shard.

68) Explain how to start the MongoDB Instance or Server?
- We have to follow the below steps for starting the MongoDB Server:
First, open the command prompt and execute the “mongod.exe” file.
On the other hand, we move to the path where we installed MongoDB.
Go to the bin folder, find the “mongod.exe” file, and double click the file for executing it.
We can go to the folder, for instance, “C: MongoDB/bin” and type mongo for connecting MongoDB by using the Shell.
69) Differences between MongoDB and RDBMS
- Basis for Comparison	MongoDB 	RDBMS
Definition	It is a non-relational database	It is a relational database management system
Working	It works over relationships among the tables, which use columns and rows	It is a document-oriented database system through fields and documents
Scalability	It is horizontally and vertically scalable	It is vertically scalable
Performance	Performance enhances with the rise in the processors	Performance enhances with the rise in the RAM capacity
Hierarchical Data Storage	It has a built-in provision to store the hierarchical data	It is hard to store the hierarchical data
Support to Joins	It does not support difficulty Joins	It supports complex joins
Query Language	It uses BSON for database querying	 It uses SQL to query the database
Javascript Support	It provides support to javascript-based clients for querying the database	It does not provide support to the javascript-based clients to query the database

70) How applications access the real-time data modifications in MongoDB?
- Applications access the real-time data modifications through the Change streams that serve as the subscriber for every collection operation like delete, insert, and update.

71) What are the different kinds of Indexes in MongoDB?
- Following are the different kinds of Indexes in MongoDB:
Default: It is the “_id” which MongoDB creates.
Compound: It is useful for multiple fields.
Multi-key: It indexes the array data.
Single field: It sorts and indexes over a single field.
Geospatial: It is useful for querying the location data.
Hashed: It indexes the hashes of the multiple fields.
MongoDB Interview Questions And Answers For Experienced
71) Define BSON?
- Binary JSON or BSON is a binary-encoded format of the JSON. BSON extends the JSON and offers various data fields and types.

72) How MongoDB stores the data?
- As it is a document-based database, MongoDB stores the documents in Binary Javascript Object Notation or BSON, which is a binary-encoded format of JSON.

73) Does MongoDB support ACID Transaction? Define ACID Transaction?
- Yes, MongoDB supports ACID Transaction. ACID refers to Atomicity, Consistency, Isolation, and Durability. Transaction manager assures that we handle these attributes. 

74) Explain Composing elements or Structure of ObjectID in MongoDB?
- In MongoDB, ObjectID is associated with the “_id” field, and MongoDB uses it as the default value of the “_id” in the documents. For generating “ObjectID”, we use the following Syntax:
ObjectId([SomeHexaDecimalValue])
Example:
ObjectId() = newObjectId
ObjectID has the following methods:
Str: This method provides the string representation of the object id.
valueOf()- This method returns hexadecimal representation of the ObjectId.
getTimeStamp()- This method returns timestamp of the ObjectId.
toString()- This method returns the string representation of the ObjectId in “ObjectId(haxstring)”.
75) How do we find array elements with multiple criteria?
- For example, if we have the below documents:

{ _id: 1, numbers: [1000, -1000]]
{ _id: 2, numbers: [500]]
When we execute the following command:

db.example.find( { numbers: { $elemMatch: { $gt: -10, $lt: 10 } } } );
76) How can we sort the user-defined function? For example, x and y are integers, and how do we calculate “x-y”?
- By executing the following code, we calculate x-y.

db.eval(function() {
return db.scratch.find().toArray().sort(function(doc1, doc2) {
return doc1.a – doc2.a
})
});
 
Versus the equivalent client-side sort:
db.scratch.find().toArray().sort(function(doc1, doc2) {
return doc1.a – doc2.b
});
By using the aggregation pipeline and “$orderby” operator, it is possible to sort.

77) Upto Which extent does the data expand to multi-slice?
- MongoDB shred stands on the collection. Therefore, we store all the substances in a mass or a lump. When we have an additional time slot, then we will have few slice data achievement options, yet when we have multiple lumps, data will be extended to numerous slices.

78) How do we retrieve MongoDB databases in Javascript Array?
- In the MongoDB terminal, we can run “Show DBS” to retrieve the existing databases. To get the MongoDB databases programmatically, we execute the following code:

use admin
dbs = db.runCommand({listDatabases: 1})
dbNames = []
for (var i in dbs.databases) { dbNames.push(dbs.databases[i].name) }
Hopefully this will help someone else.
The below will create an array of the names of the database:
var connection = new Mongo();
var dbNames = connection.getDBNames();
79) How do we update the object in the Nested Array?
By executing the following code, we update the object:

Skip code block
{
“_id” : ObjectId(“4faaba123412d654fe83hg876”),
“user_id” : 123456,
“total” : 100,
“items” : [
{
“item_name” : “my_item_one”,
“price” : 20
},
{
“item_name” : “my_item_two”,
“price” : 50
},
{
“item_name” : “my_item_three”,
“price” : 30
}
]
}
80) How do we retrieve a particular embedded document in a MongoDB collection?
- I have the collection that has an embedded document known as notes. 

Skip code block
{
“_id” : ObjectId(“4f7ee46e08403d063ab0b4f9”),
“name” : “MongoDB”,
“notes” : [
{
“title” : “Hello MongoDB”,
“content” : “Hello MongoDB”
},
{
“title” : “ReplicaSet MongoDB”,
“content” : “ReplicaSet MongoDB”
}
]
}
81) How do we query a nested Join?
- To query the nested join, we use “tested”. For example:

{“_id” : ObjectId( “abcd” ),
“className” : “com.myUser”,
“reg” : 12345,
“test” : [
{ “className” : “com.abc”,
“testid” : “pqrs” } ] }
82) Can we run more than one Javascript Operation in one mongod instance?
- Yes, we can run multiple javascript operations in one mongod instance.
