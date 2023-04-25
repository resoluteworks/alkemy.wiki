It's good practice to use a custom `data-*` HTML attribute for element selection, to shield Selenium tests from JS or CSS updates.

Alkemy provides lookup capabilities based on a globally defined test attribute. This is configured with `alkemy.testSelectorAttribute` property (see (Configuration reference)[https://github.com/cosmin-marginean/alkemy/wiki/Configuration-Reference] for more details), which allows for changing the this value later without affecting the test code.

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
