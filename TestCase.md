It's a part of [TestSuite](https://github.com/gorskip/testing-framework/wiki/Test-Suite)

Consists of:
* name
* tag
* [Rest](https://github.com/gorskip/testing-framework/wiki/Rest)
* [Expected](https://github.com/gorskip/testing-framework/wiki/Expected)

### Example:
```json
{
      "name": "Get Something",
      "tag": "mytag",
      "rest": {
        "request" : {
          "method": "GET",
          "url": "localhost:8080/application/something/1",
          "headers": {
            "Accept": "application/json"
          }
      },
      "expected": {
        "status": 200,
        "body": {
          "id":1,"message":"Some message","author":"gorskip","tags":[{"id":3,"name":"Animals"}]
        },
        "headers": {
          "Accept": "application/json",
          "Content-type": "application/json"
        }
      }
    }
  }
```
