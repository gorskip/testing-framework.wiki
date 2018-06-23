### RestMock
#### Example file:
```json
[
  {
    "name": "equal_status_contains_body",
    "expected": {
      "status": 200,
      "headers": null,
      "body": {
        "id": 1,
        "name": "Mock response",
        "type": ["mock"]
      }
    },
    "response": {
      "status": 200,
      "headers": null,
      "body": {
        "id": 1,
        "name": "Mock response",
        "type": ["test", "mock"]
      }
    }
  }
]
```
#### Usage:
```java
RestMock restMock = new Mock("fileNameFromResource")
                .restMock("mockName");
```