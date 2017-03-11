## 1.0 Overview

After observing other Object Relational Mappers (ORM) for NoSQL databases the general convention is to emulate the behaviour of systems designed for RDBMS, this is true of Hibernate OGM and Kundera. SQL databases have traditionally offered advanced searching mechanics, schema driven approaches, column divided relational structures in order to categorise data.  However with data and user increases that have occurred in recent time this approach has proven to be non scalable, especially if organisation requirements dictate the need for ACID compliant transactions.

It is therefore no longer practical to map objects using traditional mechanics. However the conundrum is that frequently RDMS's facilitate reporting, monitoring and searching mechanics in a very simple and practical manner.  It is therefore proposed that in order for a NoSQL ORM to take advantage of the scalability and speed features for key/pair value NoSQL databases as well as well facilitate reporting, monitoring and search features offered by traditional RDBMS, there must be a separation from persistence logic used for data processing and mechanics used for monitoring, searching and reporting.

The ORM itself should concern itself with persisting data, but will need to allow for other objects that are concerned with monitoring, reporting and searching. In order to do this it is proposed that a Command and Query Responsibility Segregation (CQRS) pattern be used. 

## 2.0 Requirement

* **R2.1:** Provide a generic means of mapping Data Access Objects (DAO) to a key/pair value NoSQL DB.
* **R2.2**: Provide a entity manager object that will create, retrieve, update and delete a DAO.
* **R2.3**: When DAO's are appropriatluly annotated, on mutation (any event that can occur in R2) they will announced via a producer in a seperate thread, this will produce a JSON message that can be consumed by a consumer.
* **R2.4**: Provide a generic key producer that can be linked to a DAO via annotation.

## 3.0 References

https://www.slideshare.net/arangodb/query-mechanisms-for-nosql-databases
https://msdn.microsoft.com/en-au/library/dn568103.aspx