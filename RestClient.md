```java
RestClient restClient = new RestClientBuilder().build();
Response response = restClient.execute(request);
Expected expected = restData.getExpected();

verifyIf.given(response)
        .has(expected).status()
        .contains(expected).body();
```