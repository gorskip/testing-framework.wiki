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

