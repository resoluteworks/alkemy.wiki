It's good practice to use a custom `data-*` HTML attribute for element selection, to shield Selenium tests from JS or CSS updates.

Alkemy provides lookup capabilities based on a globally defined test attribute, configured through `alkemy.testSelectorAttribute` which defaults to `data-test-selector`. This, in turn, allows changing this attribute name later without affecting the test code.

See [Configuration reference](https://github.com/cosmin-marginean/alkemy/wiki/Configuration-Reference) for more details on system properties.

Having a page
```html
<body>
    <div data-test-selector="content-div">Secure area</div>
    <div>Footer</div>
</body>"""
```

we can lookup an element using the `data-test-selector` attribute as follows:

```kotlin
context.byTestSelector("content-div").text shouldBe "Secure area"
```
