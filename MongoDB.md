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


## **LINKS** 
[https://www.interviewbit.com/mongodb-interview-questions/](https://www.interviewbit.com/mongodb-interview-questions/)
[https://twitter.com/MongoDB?ref_src=twsrc%5Egoogle%7Ctwcamp%5Eserp%7Ctwgr%5Eauthor](https://twitter.com/MongoDB?ref_src=twsrc%5Egoogle%7Ctwcamp%5Eserp%7Ctwgr%5Eauthor)
[https://www.mongodb.com/developer/quickstart/cheat-sheet/](https://www.mongodb.com/developer/quickstart/cheat-sheet/)

 [https://cheatography.com/ovi-mihai/cheat-sheets/mongodb/pdf_bw/](https://cheatography.com/ovi-mihai/cheat-sheets/mongodb/pdf_bw/)