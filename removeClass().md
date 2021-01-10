removeClass() Removes classes from the matched elements.
```js
h("h1").removeClass("badge"); // removes a badge class
h("h1").removeClass("badge", "badge-normal", "hero"); // removes 3 classes (badge, badge-normal and hero)
```