### Selecting all records from a table

Let's select all existing products from the database:

```java
List<Product> all = Select.from(products).list(connection);
```

### Using a where clause to restrain a selection

We can use a where clause to restrain the selection:

```java
// Select all products except the one with `name` 'dog'
List<Product> products = Select.from(products).where("name != ?", "dog").list(connection);
```

### Aliasing the table name

We can use an alias instead of the table name - for instance to shorten the where expression

```java
// Select all 'Labrador' products
List<Product> selection = Select.from(products, "p").where("p.name like ?", "%Labrador").list(connection);
```

### Retrieving only the first in a series of records

We can constrain our selection to the first record only:

```java
// Select the product whose `number` is 'DOG-4161' or null if none is found
Product product = Select.from(products).where("number = ?", "DOG-4161").first(connection);
```

### Using a join condition to select from multiple tables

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

We can use left joins to select data that might not exist in both tables:

```java
// Select all orders with number starting with '1000', paid or not
List<Order> selection = Select.from(orders, "o").
        leftJoin(payments, "p", "o.payment_id = p.id").
        where("o.number like ?", "1000%").
        list(connection);
```

Here is how we can order extracted records:

```java
// Select all lines of order number '00001234', sorted by line number
List<LineItem> selection = Select.from(lineItems).
                where("order_id = ?", "00001234").
                orderBy("order_line desc").
                list(connection);
```