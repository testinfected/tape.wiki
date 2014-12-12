We need a database schema to store our data. 

Let's use a local MySQL instance. We define a simple schema that maps to our object model:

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

That schema would be represented as:

Let's start with the code representation of the schema:

```java
public class Schema {

    private Schema() {}

    public static Table<Product> products() {
        TableSchema schema = new TableSchema("products");
        return new Table<Product>(schema, new ProductRecord(
                schema.LONG("id"),
                schema.STRING("number"),
                schema.STRING("name"),
                schema.STRING("description")));
    }

    public static Table<Item> itemsOf(Table<Product> products) {
        TableSchema schema = new TableSchema("items");
        return new Table<Item>(schema, new ItemRecord(
                schema.LONG("id"),
                schema.STRING("number"),
                schema.LONG("product_id"),
                schema.BIG_DECIMAL("price"),
                products));
    }

    public static Table<PaymentMethod> payments() {
        TableSchema schema = new TableSchema("payments");
        return new Table<PaymentMethod>(schema, new PaymentRecord(
            schema.LONG("id"),
            schema.STRING("payment_type"),
            schema.STRING("card_type"),
            schema.STRING("card_number"),
            schema.STRING("card_expiry_date")));
    }

    public static Table<Order> ordersWith(Table<PaymentMethod> payments) {
        TableSchema schema = new TableSchema("orders");
        return new Table<Order>(schema, new OrderRecord(
                schema.LONG("id"),
                schema.STRING("number"),
                schema.LONG("payment_id"),
                payments));
    }

    public static Table<LineItem> lineItems() {
        TableSchema schema = new TableSchema("line_items");
        return new Table<LineItem>(schema, new LineItemRecord(
                schema.LONG("id"),
                schema.STRING("item_number"),
                schema.BIG_DECIMAL("item_unit_price"),
                schema.LONG("order_id"),
                schema.INT("order_line")));
    }
}
```

Now we need to code the [Table Mapping](https://github.com/testinfected/tape/wiki/Table-Mapping).