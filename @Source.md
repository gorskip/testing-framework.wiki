```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.FIELD)
public @interface Source {

    String api();
    String db();
    String mapper();
}
```