```java
RestClient restClient = new RestClientBuilder().build();
Response response = restClient.execute(request);

response.getStatus();
response.getBody();
response.getHeaders();

```
### Response body mapping
```java
RestClient restClient = new RestClientBuilder().build();
Response<Employee> response = restClient.execute(request, Employee.class);
Employee employee = response.getBody();
```