It's a part of [Rest](https://github.com/gorskip/testing-framework/wiki/Rest) configuration
#### GET example:
```json
"request": {
          "method": "GET",
          "url": "localhost:8080/application/employee/1",
          "headers": {
            "Accept": "application/json"
          }
        }
```
#### POST example:
```json
"request": {
          "method": "POST",
          "url": "localhost:8080/application/employee",
          "body": {
            "name": "Janusz",
            "salary": 8000,
            "tasks": [
              "Task 1",
              "Task 2"
            ]
          },
          "headers": {
            "Content-Type": "application/json;charset=UTF-8"
          }
        }
```