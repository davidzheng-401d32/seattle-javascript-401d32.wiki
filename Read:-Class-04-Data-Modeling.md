# Data Modeling 
Data modeling is the process of creating a data model for the data to be stored in a database. Data model emphasizes on what data is needed and how it should be organized instead of what operations need to be performed on the data. 

**The two types of Data Models techniques are:**
1. Entity Relationship (E-R) Model
2. UML (Unified Modeling Language)

**There are 3 main types of data models:**
1. **Conceptual**: this data model defines _what_ the system contains. The purpose is to organize, scope and define business concepts and rules.
* offers organization-wide coverage of the business concepts.
* designed for a business audience.
* the focus is to represent data as a user will see it in the real world

2. **Logical**: defines _how_ the system should be implemented regardless of the DBMS (data base management system). The purpose is to develop technical map of rules and data structures. 
* describes data needs for a single project but could integrate with other logical data models based on the scope of the project.
* data attributes will have datatypes with exact precisions and length.

3. **Physical**: describes _how_ the system will be implemented using a specific DBMS system. The purpose is actual implementation of the database.
* contains relationships between tables that which addresses cardinality and nullability of the relationships.
* developed for a specific version of a DBMS, location, data storage, or technology to be used in the project. 
* columns should have exact datatypes, and lengths assigned and default values.
* primary and foreign keys, views, indexes, and access profiles, and authorizations are defined.  