### Updating an existing record

Updating an existing record is straightforward:

```java
// Update the product with `number` '12345678' to the state of the labrador instance
// and return the number of rows updated
int updated = Update.set(products, labrador).where("number = ?", "12345678").execute(connection);
```