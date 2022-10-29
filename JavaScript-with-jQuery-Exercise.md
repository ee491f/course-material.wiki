Update your first web page to use some jQuery features detailed in "JavaScript Exercises" section: https://ee491f.github.io/course-material/#javascript-exercises

---
Acceptance Criteria

- Add jQuery statement(s) that:
  - selects some element(s) on the page
  - listens for an event that happens on the selected element(s)
  - performs/triggers an action to perform on the selected element(s)
  - use one method in each of the following groups:
    - selectors: `#id`, `.class`, `element`, `[attribute_exists]`, `[attribute=value]`, `ancestor descendent`, `parent > child`, `[multiple_attribute1][multiple_attribute2]`, `multiple_selector1,multiple_selector2`, compounding/combining multiple selectors
    - traversing methods: `.add()`, `.children()`, `.each()`, `.filter()`, `.find()`, `.first()`, `.last()`, `.has()`, `.not()`, `.parent()`, `.parents()`, `.siblings()`, chaining multiple traversing methods
    - listeners: `.click()`, `.hover()`, `.on()`, `.off()`, `.change()`, `.blur()`, `.focus()`
    - effects: `.fadeIn()`, `.fadeOut()`, `.fadeToggle()`, `.hide()`, `.show()`, `.toggle()`, `.slideUp()`, `.slideDown()`, `.slideToggle()`
    - HTML tag manipulations: `.after()`, `.before()`, `.append()`, `.appendTo()`, `.prepend()`, `.prependTo()`, `.remove()`, `.replaceAll()`, `.replaceWith()`
    - HTML attributes and CSS manipulations: `.hasClass()`, `.addClass()`, `.removeClass()`, `.toggleClass()`, `.attr()`, `.css()`
- Save your web page to a GitHub repository
- Submit the link to your repository with your HTML web page with CSS and JavaScript with jQuery

---
Notes

- multiple jQuery statements can be grouped together in a single `.ready()` function block.

Bad:
```
$(document).ready(function () {
  // do something
});
$(document).ready(function () {
  // do something else
});
```
Good:
```
$(document).ready(function () {
  // do something
  // do something else
});
```