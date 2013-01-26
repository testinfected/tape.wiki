### Order Book

Customers will issue order that we record in our order book:

```java
public interface OrderBook {

    // Find an order by its unique number
    Order find(OrderNumber orderNumber);

    // Record a new order
    void record(Order order);
}
```

### Orders Database

Here's how we might implement the OrderBook:

```java
public class OrdersDatabase implements OrderBook {

    private final Connection connection;
    private final Table<PaymentMethod> payments = PaymentRecord.payments();
    private final Table<Order> orders = OrderRecord.ordersWith(payments);
    private final Table<LineItem> lineItems = LineItemRecord.lineItems();

    public OrdersDatabase(Connection connection) {
        this.connection = connection;
    }

    public Order find(OrderNumber orderNumber) {
        // Select the order
        Order order = findOrder(orderNumber);

        // handle the case when it's not found
        // ...

        // then associate its line items
        order.addLineItems(findLineItemsOf(order)));
        return order;
    }

    private Order findOrder(OrderNumber orderNumber) {
        return Select.from(orders, "_order").
                leftJoin(payments, "payment", "_order.payment_id = payment.id").
                where("_order.number = ?", orderNumber).
                first(connection);
    }

    private List<LineItem> findLineItemsOf(Order order) {
        return Select.from(lineItems).
                where("order_id = ?", idOf(order).get()).
                orderBy("order_line").
                list(connection);
    }

    public void record(Order order) {
        // Start by inserting the payment if any
        recordPayment(order);
        // then insert the order
        recordOrder(order);
        // finally cascade associated line items
        recordLineItems(order);
    }

    private void recordPayment(Order order) {
        if (!order.isPaid()) return;
        Insert.into(payments, order.getPaymentMethod()).execute(connection);
    }

    private void recordOrder(Order order) {
        Insert.into(orders, order).execute(connection);
    }

    private void recordLineItems(Order order) {
        for (LineItem lineItem : order.getLineItems()) {
            associate(order, lineItem);
            insertLineItem(lineItem);
        }
    }

    private void associate(Order order, LineItem lineItem) {
        // Use reflection to change the order field of LineItem
        orderOf(lineItem).set(order);
    }

    private void insertLineItem(LineItem lineItem) {
        Insert.into(lineItems, lineItem).execute(connection);
    }
}
```