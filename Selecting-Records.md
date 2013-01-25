Let's select all existing products from the database:

```java
List<Product> all = Select.from(products).list(connection);
```

We can use a where clause to restrain the selection:

```java
// Select all products except the one with `name` 'dog'
List<Product> products = Select.from(products).where("name != ?", "dog").list(connection);
```

We can constrain our selection to the first record only:

```java
// Select the product whose `number` is 'DOG-4161' or null if none is found
Product product = Select.from(products).where("number = ?", "DOG-4161").first(connection);
```

We can use multiple criterion when selecting products:

```java
Product maleBulldogs = Select.from(products).where("name like ? and description = ?", "%Bulldog", "male").first(connection);
```