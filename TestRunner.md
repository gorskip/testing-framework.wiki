```java
new TestRunner().run(TestSuite testSuite);
```

Can be build by [TestRunnerBuilder](https://github.com/gorskip/testing-framework/wiki/TestRunnerBuilder), example:
```java
TestRunner testRunner =   new TestRunnerBuilder()
                .addTestListener(new SoutReporter())
                .addTestListener(new HtmlReporter())
                .build();

       testRunner
               .run(testSuite)
               .report();
```