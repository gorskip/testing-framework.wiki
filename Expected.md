It's a part of [Rest](https://github.com/gorskip/testing-framework/wiki/Rest) configuration

Verification of respone can be parametrized by:
[Type](https://github.com/gorskip/testing-framework/wiki/Type)
### Example:
```json
"expected": {
  "status": 200,
  "body": {
    "author": "gorskip",
    "message": "Task",
    "tags": [
      {
        "name": "development"
      }
    ]
  },
  "headers": {
    "Content-Type": "application/json;charset=UTF-8"
  },
  "type": {}
}
```