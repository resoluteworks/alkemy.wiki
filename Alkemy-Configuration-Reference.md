# Alkemy Configuration Reference

By default, Alkemy loads configuration from system properties. The table below describes the currently supported properties and their default values.

| System property | Possible values | Default value | Description |
| --- | --- | --- | --- |
| `alkemy.browser`  | `chrome`, `firefox` | `chrome` | The browser to use with Selenium |
| `alkemy.baseUrl`  | URL | N/A | The base URL to use with the Selenium WebDriver |
| `alkemy.maximize`  | `Boolean` | `true` | Maximize the browser window at startup. Ignored when `alkemy.headless == true` |
| `alkemy.headless` | `Boolean` | `false` | Whether the Selenium browser should run in headless mode. |
| `alkemy.windowWidth` | `Int` | `0` | The width of the window. Only applicable when `alkemy.headless == true` or `alkemy.maximize == false` |