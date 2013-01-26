### Deleting all records from a table

Deleting all records from a table is as simple as:

```java
// Delete all products from the database and return the number of rows deleted
int deleted = Delete.from(products).execute(connection);
```

### Deleting specific records

A more common use case in a CRUD scenario would be to delete a single record:

```java
// Delete product with `number` '12345678'
int deleted = Delete.from(products).where("number = ?", "12345678").execute(connection);
```