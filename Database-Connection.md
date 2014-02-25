We can use the DriverManagerDataSource do get a JDBC connection to our database:

```java
DataSource dataSource = new DriverManagerDataSource("jdbc:mysql://localhost:3306/petstore", "root", "");
Connection connection = dataSource.getConnection();
// ...
connection.close();
```

Let's see how to use our mapping to access our [Product Database](https://github.com/testinfected/tape/wiki/Product-Catalog).