## 1. Schema diagram

The following picture describes the database schema which is used in StudentData project:

![Database schema design](https://github.com/JoeFu/mseproject/blob/master/Documents/Architecture%20and%20design/Database_Design.png)

This database was constructed with five basic tables: Event, User, UserType, EventType and Component. "Event", which is the most important table of the database, contains all histories of activities of users. The Event table has one-many relationship with three other tables: EventType, User and Component. There is a field in the User table called "FKParentId" obtaining a self-reference to the primary key "Id" in the same table. This reference intentionally solves the problem of combining users of both Web Submission and Moodle Forum data sources which have different "Id" formats into the "User" table of the new database. And here is the link to the script for generating database schema and data: [Database schema](https://github.com/JoeFu/mseproject/blob/master/Database/GenerateDataAndSchema%2347.sql)
