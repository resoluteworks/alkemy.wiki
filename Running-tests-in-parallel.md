Alkemy provides support for running multiple tests in parallel using a pool of WebDriver (browser) instances. This process uses the native [Kotest parallelism settings](https://kotest.io/docs/framework/project-config.html#parallelism), so you only need to set that to the desired thread count as per Gradle example below.

Whether parallel or single-threaded, Alkemy always manages the browser instances and shuts all of them down when for you the test finishes. No specific code changes are required when running multiple browsers in parallel.

Read more about Kotest concurrency [here](https://kotest.io/docs/framework/concurrency.html#concurrency-mode).

```groovy
test {
    ...
    systemProperty "kotest.framework.parallelism", "4"
    ...
}

```
