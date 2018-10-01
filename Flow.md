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
        compare(testCase, Employee.class);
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
Database Test implementation 
```java
@Test("Get all employees")
public void test(TestCase testCase) {
    String query = "select * from employee";
    List<Employee> employees = dbClient.query(query, Employee.class);
    assert employees.size() == 2;
}

```
Rest Test implementation 
```java
@Test("Get all employees")
public void test(TestCase testCase) {
     
     Request request = new Request();
     request.setUrl("http://localhost:8090/employee");
     request.setMethod("GET");
     Response<List<Employee>> response = restClient.execute(request);
     assert response.getBody().size() == 2;

}

```