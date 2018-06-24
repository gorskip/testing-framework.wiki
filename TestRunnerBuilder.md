```java
TestRunner testRunner =   new TestRunnerBuilder()
                .addTestListener(new SoutReporter())
                .addTestListener(new HtmlReporter())
                .build();

       testRunner
               .run(testSuite)
               .report();
```