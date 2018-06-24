```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.FIELD)
public @interface Source {

    String rest();
    String db();
    String mapper();
}
```
### rest()
Field name in returned response body. If not set name of class field is taken.
### db()
Column name in database respone. If not set name of class field is taken.