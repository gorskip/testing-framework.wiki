It's a part of [Rest](https://github.com/gorskip/testing-framework/wiki/Rest)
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
  }
}
```