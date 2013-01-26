### Mapping Java to SQL with Records

We define our Java to SQL mapping using Records: 

```java
public interface Record<T> {

    T hydrate(ResultSet rs) throws SQLException;

    void dehydrate(PreparedStatement st, T entity) throws SQLException;

    void handleKeys(ResultSet keys, T entity) throws SQLException;
}
```

A Record is responsible for translating to and from JDBC ResultSets. That means:

1. Hydrating Objects from ResultSets
1. Dehydrating Objects to ResultSets
1. Handling database auto generated keys

Records are not generated, you have to code them using plain Java.

### Going further
For more information, have a look at the [Table Mapping](https://github.com/testinfected/tape/wiki/Table-Mapping) from the Tutorial.