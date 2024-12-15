**Dependencies and pom.xml Configuration**

In pom.xml, the configuration file defines a Maven project with a group ID of org.example, an artifact ID of final-project, and a version of 1.0-SNAPSHOT. It uses Java version 22 for compilation and encoding source files in UTF-8. Additionally, it declares a dependency on the H2 Database version 1.4.200.

**Initializing the Database with init.sql**

*init.sql provides schema creation, table creation, and data insertion. It:

Ensures the test schema exists.
Drops and recreates tables (schedule, profile, registration, progress, rating).
Inserts sample data for testing or development.*