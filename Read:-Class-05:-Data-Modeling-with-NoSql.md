# Key Differences between SQL and NoSQL
* SQL databases are primarily relational, whereas NoSQL databases are primarily non-relational. 
* SQL DBs are table based, whereas NoSQL DBs are document based, key-value pairs, graph DBs, or wide-column stores. 
* SQL DBs have predefined schema, whereas NoSQL DBs have dynamic schema for unstructured data. 
* SQL DBs are vertically scalable, whereas the NoSQL DBs are horizontally scalable. 
* SQL DBs uses SQL (structured query language) for defining and manipulating the data; in NoSQL database, queries are focused on collection of documents. 
* For DB types: on a high-level, we can classify SQL DBs as either open-source or close-sourced from commercial vendors. NoSQL DBs can be classified on the basis of way of storing data as graph DBs, key-value store DBs, etc. 

## NoSQL Database Examples
**Mongodb** is one of the most popular document based NoSQL database as it stores data in JSON like documents. It is non-relational database with dynamic schema. 

## Conceptual Techniques
### Denormalization
Denormalization can be defined as the copying of the same data into multiple documents or tables in order to simplify/optimize query processing or to fit the user's data into a particular data model. 

### Aggregates
* Key-value stores and graph databases typically do not place constraints on values, so values can be comprised of arbitrary format. 
* All major genres of NoSQL provide soft schema capabilities; soft schema allows one to form classes or entities with complex internal structures.
