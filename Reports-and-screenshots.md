Alkemy uses [Extent Report](https://www.extentreports.com/) to produce an HTML output of the test run. These can be configured using the `alkemy.report.*` system properties, as described in the [Configuration reference](https://github.com/cosmin-marginean/alkemy/wiki/Configuration-Reference).

## Screenshots
By default, Alkemy produces a screenshot on a test failure, which is sufficient for most use cases to capture the conditions of the browser at the time of the error. However, you can explicitly produce a screenshot at any point in the test flow, as per example below. For a complete example see the [Screenshot](https://github.com/cosmin-marginean/alkemy/blob/main/sample-project/src/test/kotlin/com/test/Screenshots.kt) test in the sample project.

```kotlin
val report = context.report
val driver = context.get("/login")
report.screenshot(testCase)

driver.typeIn("username", "tomsmith")
report.screenshot(testCase, "Username entered")
```