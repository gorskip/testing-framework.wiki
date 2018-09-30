Test
```java
@Story("Employee module")
public class EmployeeTest extends TestStory {

    @Test("Get all employees")
    public void test(TestCase testCase) {

    }
}
```

Entity

```java
@Data
@EqualsAndHashCode
public class Employee {

    private Long id;

    @Column(name = "EMPLOYEE_NAME")
    private String name;

    private Double salary;
}
```
Test implementation
```java
    @Test("Get all employees")
    public void test(TestCase testCase) {
        String query = "select * from employee";
        List<Employee> dbResponse = dbClient.query(query, Employee.class);
    }


```