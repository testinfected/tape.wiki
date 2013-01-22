## Our example

Consider a shopping application with a simplistic domain. 

There are products, and items associated to these products. There are also orders composed of order lines. An order line references an item and holds the price of that item at purchase time. Finally, orders are paid by customers with a choice of payment methods, one of them being credit card payment.

![Our Domain Model](http://yuml.me/diagram/scruffy;/class/// Cool Class Diagram, [Product]<>-items*>[Item], [Order]++-0..*>[LineItem], [Order]1-0..1>[<<PaymentMethod>>], [<<PaymentMethod>>]^-.-[CreditCardPayment])

## The Object Model

We need an object model for our domain. Let's do something simple. 

So we have Products:
```java
public class Product {

    // We use a surrogate key for our domain objects
    private Long id;
    private String number;
    private String name;
    private String description;

    public Product(String number, String name, String description) {
        this.number = number;
        this.name = name;
        this.description = description;
    }

   // some methods to do things on Products
}
```

And Items associated to those Products:

```java
public class Item {

    private Long id;
    private String number;
    private Product product;
    private BigDecimal price;

    public Item(String number, Product product, BigDecimal price) {
        this.number = number;
        this.product = product;
        this.price = price;
    }

    // some methods to do things with Items
}
```

We also have Orders:

```java
public class Order {

    private Long id;
    private final OrderNumber number;
    private final List<LineItem> lines = new ArrayList<LineItem>();

    private PaymentMethod paymentMethod;

    public Order(String number) {
        this.number = number;
    }

    public void addItem(Item item) {
        addLineItem(LineItem.from(item));
    }

    public void addLineItem(LineItem lineItem) {
        lines.add(lineItem);
    }

    public List<LineItem> getLineItems() {
        return Collections.unmodifiableList(lines);
    }

    public void paidUsing(PaymentMethod paymentMethod) {
        this.paymentMethod = paymentMethod;
    }

    // more methods to do things with Orders
}
```

Each Order is composed of LineItems:

```java
public class LineItem  {

    private Long id;
    private String itemNumber;
    private BigDecimal itemUnitPrice;
    private int quantity;
    private Order order;

    public static LineItem from(Item item) {
        return new LineItem(
                item.getNumber(),
                item.getPrice());
    }

    public LineItem(String itemNumber, BigDecimal itemUnitPrice) {
        this.itemNumber = itemNumber;
        this.itemUnitPrice = itemUnitPrice;
        this.quantity = 1;
    }

    public void incrementQuantity(int count) {
        quantity += count;
    }

    // more things we can do with LineItems
}
```

## The Database

We need a database schema to store our data. Let's use a local MySQL instance and make a simple schema that maps to our object model:

```sql
create database petstore;

use petstore;

create table products (
  id bigint not null auto_increment,
  number varchar(8) not null unique,
  name varchar(255) not null,
  description text,
  primary key(id)
);

create table items (
  id bigint not null auto_increment,
  number varchar(8) not null unique,
  product_id bigint not null,
  price decimal(10,2) not null,
  primary key(id),
  constraint item_product foreign key(product_id) references products(id)
);

create table payments (
  id bigint not null auto_increment,
  card_type varchar(255) default null,
  card_number varchar(255) default null,
  card_expiry_date varchar(255) default null,
  payment_type varchar(64) not null,
  primary key(id)
);

create table orders (
  id bigint not null auto_increment,
  number varchar(8) not null unique,
  payment_id bigint default null,
  primary key(id),
  constraint order_payment foreign key(payment_id) references payments(id)
);

create table line_items (
  id bigint not null auto_increment,
  item_number varchar(8) not null unique,
  item_unit_price decimal(10,2) not null,
  quantity smallint default null,
  order_id bigint not null,
  order_line smallint default null,
  primary key(id),
  constraint line_item_order foreign key(order_id) references orders(id)
)
```

## Connecting to the database

We can use the DriverManagerDataSource do get a JDBC connection to our database:

```java
DataSource dataSource = new DriverManagerDataSource("jdbc:mysql://localhost:3306/petstore", "root", "");
Connection connection = dataSource.getConnection();
// ...
connection.close();
```

## Defining the table mapping

We define our Java to SQL mapping using Records. A Record is responsible for translating to and from JDBC ResultSets. That means:

1. Hydrating Objects from ResultSets
1. Dehydrating Objects to ResultSets
1. Handling database auto generated keys

Our ProductRecord, which maps Products to the database, looks like this:

```java
public class ProductRecord extends AbstractRecord<Product> {
    // Create a Table instance to represent the `products` table in the database
    private final Table<Product> products = new Table<Product>("products", this);
 
    // Define type safe columns for the `products` table 
    private final Column<Long> id = products.LONG("id");
    private final Column<String> number = products.STRING("number");
    private final Column<String> name = products.STRING("name");
    private final Column<String> description = products.STRING("description");

    // Create a new instance of Product from a ResultSet
    public Product hydrate(ResultSet rs) throws SQLException {
        Product product = new Product(number.get(rs), name.get(rs), description.get(rs));
        idOf(product).set(id.get(rs));
        return product;
    }

    // Flush an existing Product to a PreparedStatement
    public void dehydrate(PreparedStatement st, Product product) throws SQLException {
        // Use reflection to read the id field, which has no accessor
        id.set(st, idOf(product).get());
        number.set(st, product.getNumber());
        name.set(st, product.getName());
        description.set(st, product.getDescription());
    }

    // Make the table mapping available
    public static Table<Product> products() {
        return new ProductRecord().products;
    }
}
```

Given that all our entities use a surrogate key, the AbstractRecord captures the common behaviour of updating the id field with the generated value from the database:

```java
public abstract class AbstractRecord<T> implements Record<T> {

    // Use reflection to update the id field with the value generated by the database
    public void handleKeys(ResultSet keys, T entity) throws SQLException {
        Access.idOf(entity).set(generatedId(keys));
    }

    // We now there is a single generated key as a Long
    private long generatedId(ResultSet rs) throws SQLException {
        rs.first();
        return rs.getLong(1);
    }
}
```