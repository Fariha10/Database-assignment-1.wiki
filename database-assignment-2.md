

Centralized Database Management System 

A centralised database (sometimes abbreviated CDB) is a database that is located, stored, and maintained in a single location. This location is most often a central computer or database system, for example a desktop or server CPU, or a mainframe computer. In most cases, a centralised database would be used by an organisation (e.g. a business company) or an institution (e.g. a university.) Users access a centralised database through a computer network which is able to give them access to the central CPU, which in turn maintains to the database itself



Distributed  Database Management System 

A DDBMS (distributed database management system) is a centralized application that manages a distributed database as if it were all stored on the same computer. The DDBMS synchronizes all the data periodically, and in cases where multiple users must access the same data, ensures that updates and deletes performed on the data at one location will be automatically reflected in the data stored elsewhere.



Advantages to Centralized Data Management

1. Data transformation:
With centralized data management, data can be 
easily transposed, transformed and managed by experienced programming and 
statistical staff to suit various analysis needs of a specific study or related 
ancillary study.

2.Data security:

Data is stored securely with documentation and 
administration of access authorization such that it cannot be accessed unless 
someone is given direct privileges through a tightly controlled process. A 
secure central data repository also negates the need to store study related data 
on multiple platforms and mediums which might be lost either during or following 
completion of a study.

3.Data sharing:

COMPASS data repositories and experienced programming 
staff facilitate creation and export of data into different formats. Upon 
request, data dumps can be created in requested formats for sharing with other 
informatics systems. In addition, data stored in a single location is accessible 
by multiple sites with tightly managed viewing privileges.

4.Disaster recovery:

COMPASS data repositories are backed up on a regular 
basis and can be restored in case of server failure or occurrence of natural 
disasters. Hardware redundancy is also maintained at both the server and the 
infrastructure levels. This, along with professional server management, insures 
that a greater than 99% system uptime is maintained.


Disadvantages to Centralized Data Management

Centralised databases also have a certain amount of limitations, such as those described below:
Centralised databases are highly dependent on network connectivity. The slower the internet connection is, the longer the database access time needed will be. 
Bottleneck can occur as a result of high traffic. 
Limited access by more than one person to the same set of data as there is only one copy of it and it is maintained in a single location. This can lead to major decreases in the general efficiency of the system. 
If there is no fault-tolerant setup and hardware failure occurs, all the data within the database will be lost. 
Since there minimal to none data redundancy, if a set of data is unexpectedly lost it is very hard to retrieve it back, and in most cases it would have to be done manually


Advantages of Distributed Database Management System


1. Increased reliability and availability 

 A distributed database system is robust to failure to some extent. Hence, it is reliable when compared to a Centralized database system. 
2. Local control 

 The data is distributed in such a way that every portion of it is local to some sites (servers). The site in which the portion of data is stored is the owner of the data. 
3. Modular growth 

Growth is easier. We do not need to interrupt any of the functioning sites to introduce (add) a new site. Hence, the expansion of the whole system is easier. Removal of site is also does not cause much problems. 

4. Lower communication costs (More Economical) 

Data are distributed in such a way that they are available near to the location where they are needed more. This reduces the communication cost much more compared to a centralized system. 

5. Faster response 

Most of the data are local and in close proximity to where they are needed. Hence, the requests can be answered quickly compared to a centralized system. 
6. Reflects the organizational structure 

 Normally, database is fragmented into various locations wherever we have controls. 
7. Secured management of distributed data 

 Various transparencies like network transparency, fragmentation transparency, and replication transparency are implemented to hide the actual implementation details of the whole distributed system. In such way, Distributed database provides security for data. 
8. Robust 

The system is continued to work in case of failures. For example, replicated distributed database performs in spite of failure of other sites. 
9. Complied with ACID properties 

Distributed transactions demands Atomicity, Consistency, Isolation, and Reliability. 
10. Improved performance and Parallelism in executing transactions can be achieved. 

Disadvantages of Distributed Database Systems

1. Complex Software 

Complex implementation. Costs more in terms of software cost compared to a centralized system. Additional software might be needed in most of the cases over a centralized system. 
2. Increased Processing overhead 

It costs many messages to be shared between sites to complete a distributed transaction. 
3. Data integrity 

Data integrity becomes complex. Too much network resources may be used. 

4. Different data formats might be used – This may cost time. 

5. Deadlock is difficult to handle compared to a centralized system. 

6. May cause much more network traffic in case of write operation in a replicated form of distributed database. 

7. Distributed System supported Operating System is required to implement distributed database system. 

8. The data shared between sites over networks are vulnerable to attack. Hence, network oriented security protocols to be used based on the sensitivity of data shared. 

9. More complex in terms database design – According to various applications, we may need to fragment a database, or replicate a database or both.10. Handling failures is a difficult task. In some cases, we may not distinguish site failure, network partition, and link failure.

Centralised databases vs. Distributed databases
The underlying idea of centralised databases is that they should be able to receive, maintain, and complete every single request that the main system must perform by themselves. There is only one database file, kept at a single location on a given network.
A distributed database, however, is a database in which all the information is stored on multiple physical locations. Distributed databases are divided into two groups: homologus and hetrologous It relies on replication and duplication within its multiple sub-databases in order to maintain its records up to date. It is composed of multiple database files, all controlled by a central DBMS.
The main differences between centralised and distributed databases arise due to their respective basic characteristics. Differences include but are not limited to:
Centralised databases store data on a single CPU bound to a single certain physical/geographical location. Distributed databases, however, rely on a central DBMS which manages all its different storage devices remotely, as it is not necessary for them to be kept in the same physical and/or geographical location. 
As outlined above, centralised databases are easier to maintain up to date than distributed databases. This is so because distributed databases require additional (often manual) work to keep the data stored relevant, and to avoid data redundancy, as well as to improve the overall performance.
If data is lost in a centralised system, retrieving it would be much harder. If, however, data is lost in a distributed system, retrieving it would be very easy, because there is always a copy of the data in a different location of the database. 
Designing a centralised database is generally much less complex than designing a distributed database, as distributed database systems are based on a hierarchical structure.
