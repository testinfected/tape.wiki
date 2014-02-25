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
We can use multiple criterion when selecting products:

```java
Product maleBulldogs = Select.from(products).where("name like ? and description = ?", "%Bulldog", "male").first(connection);
```

### Aliasing the table name

We can use an alias instead of the table name - e.g. to shorten the where expression:

```java
// Select all products with name ending with 'Labrador'
List<Product> selection = Select.from(products, "p").where("p.name like ?", "%Labrador").list(connection);
```

### Retrieving only the first in a series of records

We can constrain our selection to the first record only:

```java
// Select the product whose `number` is 'DOG-4161' or null if none is found
Product product = Select.from(products).where("number = ?", "DOG-4161").first(connection);
```

### Using a join condition to select from multiple tables

We can select records from multiple tables using joins this way:

```java
// Select all items related to products with name ending with 'Bulldog'
List<Item> bulldogs = Select.from(items).
        join(products, "items.product_id = products.id").
        where("products.name = ?", "Bulldog").
        list(connection);
```

We can also alias join table names:

```java
// Alias `items` as 'item' and `products` as 'product'
List<Item> bulldogs = Select.from(items, "item").
        join(products, "product", "item.product_id = product.id").
        where("product.name = ?", "Bulldog").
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

### Ordering extracted records

Here is how we would order records:

```java
// Select all lines of order number '00001234', sorted by line number
List<LineItem> selection = Select.from(lineItems).
                where("order_id = ?", "00001234").
                orderBy("order_line desc").
                list(connection);
```