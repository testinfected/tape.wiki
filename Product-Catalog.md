### Product Catalog

Let's define an interface to represent a catalog of products (in DDD terms, a Repository):

```java
public interface ProductCatalog {

    void add(Product product) throws DuplicateProductException;

    Product findByNumber(String productNumber);
 
    List<Product> findByKeyword(String keyword);
}
```

### Products Database

Here's how we could implement the Product Catalog:

```java
public class ProductsDatabase implements ProductCatalog {

    private final Connection connection;
    private final Table<Product> products = ProductRecord.buildTable();

    public ProductsDatabase(Connection connection) {
        this.connection = connection;
    }

    public void add(Product product) throws DuplicateProductException {
        try {
            Insert.into(products, product).execute(connection);
        } catch (JDBCException e) {
            if (e.causedBy(SQLIntegrityConstraintViolationException.class)) throw new DuplicateProductException(product, e.getCause());
            throw e;
        }
    }

    public Product findByNumber(String productNumber) {
        return Select.from(products).where("number = ?", productNumber).first(connection);
    }

    public List<Product> findByKeyword(String keyword) {
        return Select.from(products).
                where("lower(name) like ? or lower(description) like ?", matchAnywhere(keyword), matchAnywhere(keyword)).
                list(connection);
    }

    private static String matchAnywhere(final String pattern) {
        return "%" + pattern + "%";
    }
}
```

