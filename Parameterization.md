Test suite configuration can be parametrized with cascade parametrization.
Each configuration sub-element takes value of local paramater, if its not exists parent parameter value is taken.
Places where _:paramName_ is used will be replaced with value of param with name: _paramName_
### Example:
#### Raw test suite configuration
```json
{
  "name": "Name of suite",
  "params": {
    "apiUrl": "http://localhost:8085/application",
    "bodyExpectedType": "CONTAIN"
  },
  "tests": [
    {
      "params": {
        "employeeName": "Janusz",
        "departmentName": "DEPARTMENT_NAME"
      },
      "name": "Create new employee",
      "tag": "post",
      "rest": {
        "params": {
          "departmentName": "IT"
        },
        "request" : {
          "method": "POST",
          "url": ":apiUrl/employee",
          "body":
          {
            "name": ":employeeName",
            "department": ":departmentName"
          },
          "headers": {}
        },
        "expected": {
          "status": 200,
          "body": {
            "name":":employeeName",
            "department": ":departmentName"
          },
          "headers": {},
          "type": {
            "status": 201,
            "body": ":bodyExpectedType",
            "withOrder" : false
          }
        }
      },
      "db": {
        "query": "SELECT NAME, :departmentName FROM EMPLOYEE"
      }
    }
  ]
}
```

