## Our example

Consider a shopping application with a simplistic domain. 

There are products, and items associated to these products. There are also orders composed of order lines. An order line references an item and holds the price of that item at purchase time. Finally, orders are paid by customers with a choice of payment methods, one of them being credit card payment.

![Our Domain Model](http://yuml.me/diagram/scruffy;/class/// Cool Class Diagram, [Product]<>-items*>[Item], [Order]++-0..*>[LineItem], [Order]1-0..1>[<<PaymentMethod>>], [<<PaymentMethod>>]^-.-[CreditCardPayment])

Continue to [Object Model](https://github.com/testinfected/tape/wiki/Tutorial)
