jdbc-simple is a zero-dependency wrapper around the standard JDBC API which significantly simplifies interactions with SQL databases. For example,

```java
    Connection connection = DB.getConnection("jdbc:hsqldb:mem:test", "sa", "");
    
    String username = connection.fetchString("select username from users where id = ?", 1);

    // OR

    User user = connection.fetchEntity(
        User.class,
        "select id, username, password, active, last_active, balance from users where id = ?",
        1
    );
```