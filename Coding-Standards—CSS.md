# Cascading Style Sheets

CSS is the standard language for styling web pages. Together with [Hypertext Markup Language (HTML)][mdn-html] and [JavaScript (JS)][mdn-js], it forms the core of the web.

Learn more about CSS from the [Mozilla Developer Network][mdn-css].

## Structure

Write modular, descriptive, [utility-first CSS](https://gomakethings.com/my-css-methodology/).

As much as possible, list rules in DOM order.

Avoid using multiple selectors for single rule. If you must use multiple selectors, however, then place selectors on separate lines and list them alphabetically according to specifity (i.e., type, then class, then id).

Indent `property: value;` declarations with four spaces, not tabs.

Put a colon followed by a single space between `property` and `value`, followed by a semicolon.

```css
element,
.class-selector,
#id_selector {
    property: value;
}
```

[mdn-css]: https://developer.mozilla.org/en-US/docs/Web/CSS/
[mdn-html]: https://developer.mozilla.org/en-US/docs/Web/HTML/
[mdn-js]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/