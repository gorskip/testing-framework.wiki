[Test Suite configuration](https://github.com/gorskip/testing-framework/wiki/Test-Suite) can be parametrized with cascade parametrization.
Each configuration sub-element takes value of local paramater, if its not exists parent parameter value is taken.
Places where _:paramName_ is used will be replaced with value of param with name: _paramName_
## Example:
### Raw test suite configuration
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
##### Suite parameter:
```json
"url": ":apiUrl/employee"
```
_:apiUrl_ will be replaced with value from [TestSuite](https://github.com/gorskip/testing-framework/wiki/Test-Suite) parameter _apiUrl_
#####  Test parameter
```json
"body": {
  "name": ":employeeName",
  "department": ":departmentName"
}
```
_name_ parameter value will be replaced with value from [Test](https://github.com/gorskip/testing-framework/wiki/TestCase) parameter _employeeName_
##### Rest parameter
```json
"body": {
  "name": ":employeeName",
  "department": ":departmentName"
}
```
_department_ parameter value will be replaced with value from [Rest](https://github.com/gorskip/testing-framework/wiki/Rest) parameter _departmentName_
```json
"type": {
  "status": 201,
  "body": ":bodyExpectedType",
  "withOrder": false
}
```
_body_ parameter value will be replaced with value from [Test](https://github.com/gorskip/testing-framework/wiki/TestCase) parameter _bodyExpectedType_

### Parametrized configuration result:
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
        "request": {
          "method": "POST",
          "url": "http://localhost:8085/application/employee",
          "body": {
            "name": "Janusz",
            "department": "IT"
          },
          "headers": {}
        },
        "expected": {
          "status": 200,
          "body": {
            "name": "Janusz",
            "department": "IT"
          },
          "headers": {},
          "type": {
            "status": 201,
            "body": "CONTAIN"
          }
        }
      },
      "db": {
        "query": "SELECT NAME, DEPARTMENT_NAME FROM EMPLOYEE"
      }
    }
  ]
}
```

