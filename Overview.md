## Overview

After observing other Object Relational Mappers (ORM) for NoSQL databases the general convention is to emulate the behaviour of systems designed for RDBMS, this is true of Hibernate OGM and Kundera. 

## Requirement

* **R1:** Provide a generic means of mapping Data Access Objects (DAO) to a key/pair value NoSQL DB.
* **R2**: Provide a entity manager object that will create, retrieve, update and delete a DAO.
* **R3**: When DAO's are appropriatluly annotated, on mutation (any event that can occur in R2) they will announced via a producer in a seperate thread, this will produce a JSON message that can be consumed by a consumer.
* **R4**: Provide a generic key producer that can be linked to a DAO via annotation.
