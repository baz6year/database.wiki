1. **Error:** "Database connection failed"
* **Cause:** The system could not connect to the database.
* **Solution:**
Ensure that the database service is running.
Verify that the connection settings in DBUtils (e.g., dbURL, dbUsername, dbPassword) match your local database configuration.
Check your PostgreSQL credentials and ensure the database schema (test) has been initialized with init.sql.

2. **Error:** "Invalid login credentials"
* **Cause:** The entered username or password does not match any user in the system.
* **Solution:**
Ensure you are entering the correct username and password as defined in the user database.
If testing, ensure you have seeded the user table with the correct data.

3. **Issue:** "Application does not start" 
* **Cause:** Missing dependencies or incorrect Java version.
* **Solution:**
Ensure that you are using Java 22 or higher as specified in pom.xml.
Run mvn clean install to ensure all dependencies are downloaded.
Verify that your IDE or command-line environment is configured correctly for Maven.

4. **Error:** "Table not found"
* **Cause**: The database schema has not been initialized.
* **Solution:**
Run the init.sql script to create the required tables and insert initial data.
Check the database connection to ensure the correct schema is being used (test).

5. **Problem:** "Event not visible in the schedule"
* **Cause:** The event may not have been properly added to the database.
* **Solution:**
Verify the event creation using the appropriate CRUD method for your role.
Check the schedule table in the database to ensure the event exists and has correct details.
