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

Next let's define the [Database Schema](https://github.com/testinfected/tape/wiki/Database-Schema).