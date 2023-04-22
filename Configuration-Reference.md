By default, Alkemy loads configuration from system properties. The table below describes the currently supported properties and their default values.

| System property | Possible values | Default value | Description |
| --- | --- | --- | --- |
| `alkemy.browser`  | `chrome`, `firefox` | `chrome` | The browser to use with Selenium |
| `alkemy.baseUrl`  | URL | N/A | The base URL to use with the Selenium WebDriver |
| `alkemy.incognito` | Boolean | `true`| Indicates whether the Selenium browser will run in incognito (private window) mode |
| `alkemy.maximize`  | `Boolean` | `true` | Maximize the browser window at startup. Ignored when `alkemy.headless == true` |
| `alkemy.headless` | `Boolean` | `false` | Whether the Selenium browser should run in headless mode. |
| `alkemy.windowWidth` | `Int` | `0` | The width of the window. Only applicable when `alkemy.headless == true` or `alkemy.maximize == false` |
| `alkemy.windowHeight` | `Int` | `0` | The height of the window. Only applicable when `alkemy.headless == true` or `alkemy.maximize == false` | `alkemy.implicitWaitMs` | `Long` | `5000` | The implicit Selenium WebDriver wait |
| `alkemy.testSelectorAttribute` | `String` | `data-test-selector` | The custom HTML attribute as a test selector. | 
| `alkemy.report.enabled` | `Boolean` | `true` | Enable/disable Extent Reports. Read more about reports [here](https://github.com/cosmin-marginean/alkemy/wiki/Reports-and-screenshots). |
| `alkemy.report.screenshotDir` | `String` | `build/reports/screenshots` | The directory where all screenshots are stored. Read more about screenshots [here](https://github.com/cosmin-marginean/alkemy/wiki/Reports-and-screenshots). |
| `alkemy.report.htmlReport` | `String` | `build/reports/extent-report.html` | Output file for the Extent report. |