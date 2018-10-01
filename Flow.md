Rest request: http://localhost:8090/employee

Rest response:
```java
[
   {
      "id": 1,
      "name": "John Smith",
      "salary": 5000
   },
   {
      "id": 2,
      "name": "Mambo Jumbo",
      "salary": 9000
   }
]
``` 
Database response:
```java
query: select * from employee

ID|EMPLOYEE_NAME|SALARY
1 |"John Smith" |5000
2 |"Mambo Jumbo"|9000
```
Create Entity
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
Test definition
```java
{
  "name": "Employee module",
  "tests": [
    {
      "name": "Get all employees",
      "rest": {
        "request" : {
          "method": "GET",
          "url": "http://localhost:8090/employee",
          "headers": {
            "Accept": "application/json"
          }
        },
        "expected": {
          "status": 200
        }
      },
      "db": {
        "query": "select * from employee"
      }
    }
  ]
}
```
Story implementation
```java

@Story("Employee module")
public class EmployeeTest extends StoryTest {

    @Test("Get all employees")
    public void getEmployeesTest(TestCase testCase)  {
       
    }
}

```
Test implementation:
```java

    @Test("Get all employees")
    public void getEmployeesTest(TestCase testCase) throws SQLException {
         verify(testCase, Employee.class);
    }
```

Validation:
```java
@Data
@EqualsAndHashCode

@Validator(name = EmployeeValidator.class)
public class Employee {
```

```java
public class EmployeeValidator extends Validator<Employee> {

    @Override
    void validate(Employee entity) {

    }
}
```
```java
    @Override
    void validate(Employee entity) {
        hasMinSize(entity.getName(), 5, "Employee name");
    }
```
All methods:

![validation methods](https://image.ibb.co/iqCxuK/methods.jpg)