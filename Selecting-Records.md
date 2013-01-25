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
Product maleBulldog = Select.from(products).where("name like ? and description = ?", "%Bulldog", "male").first(connection);
```

We can also select records from multiple tables using joins:

```java
// Select all items related to products with name ending with 'Bulldog'
List<Item> bulldogs = Select.from(items).
        join(products, "items.product_id = products.id").
        where("products.name = ?", "Bulldog").
        list(connection);
```

We might want to alias the table names - say to shorten the expression:

```java
// Alias `items` as 'i' and `products` a 'p'
List<Item> bulldogs = Select.from(items, "i").
        join(products, "p", "i.product_id = p.id").
        where("p.name = ?", "Bulldog").
        list(connection);
```