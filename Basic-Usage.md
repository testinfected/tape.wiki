## Connecting to the database

You can use the DriverManagerDataSource do get a JDBC connection to your database:

```java
DataSource dataSource = new DriverManagerDataSource("jdbc:mysql://localhost:3306/petstore", "root", "");
Connection connection = dataSource.getConnection();

// ...

connection.close();
```