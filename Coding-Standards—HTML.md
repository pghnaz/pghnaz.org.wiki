# Hypertext Markup Language

[HTML][mdn-html] is the standard language for structuring web pages. Together with [Cascading Style Sheets (CSS)][mdn-css] and [JavaScript (JS)][mdn-js], it forms the core of the web. 

Learn more about HTML from the [Mozilla Developer Network][mdn-html].

## Symantic Markup

Avoid using `<div>` tags when a sematic HTML5 element is available, like `<header>`, `<main>`, `<nav>`, `<article>`, `<section>`, `<aside>`, or `<footer>`.

Similarly, only use elements for their [intended purposes](https://developer.mozilla.org/en-US/docs/Web/Guide/HTML/HTML5).

Alternate nesting `<article>` and `<section>` tags to preserve the implicit outline structure.

### Self-Closing Elements

Omit the trailing slash for self-closing elements.

**Correct**: 
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

**Incorrect**: 
```html
<meta name="viewport" content="width=device-width, initial-scale=1" />
```

### Attributes and Tags

Use the HTML5 doctype
**Correct**: 
```html
<!DOCYTPE html>
```

**Incorrect**: 
```html
<!doctype html>
```

Only use valid HTML elements. **All tags and attributes should be written in lowercase**.

### Quotes and Text Separators Within Values

Use double quotes `"` `"` for HTML attributes.

Do not widow attributes (e.g., `id=""`). All attributes should have a value, and all attribute values should be descriptive of the _Manual_ content or feature they are facilitating.

Do not orphan attribute values (e.g., `class="not-in-stylesheets"`). Only add attributes and values that are actually referenced in stylesheets and scripts.

When an attribute value is represented by two or more words, use an underscore `_` to space words in `data-`, `id`, and `name` attributes but a hyphen `-` in `class` names and other attributes.

**Correct**: 
```html
<header id="site_header" class="site-header">
```

**Incorrect**: 
```html
<header id=site-header class=site_header>
```

### Indentation and Line Length

Indentation should follow the DOM tree. Use four spaces, not tab characters.

Individual lines of code should aspire to be shorter than 80 columns, but not longer 120 columns. If nesting becomes too deep or if a line becomes too long to fit without wrapping to a new line, then consider breaking the code into a separate block.

[mdn-css]: https://developer.mozilla.org/en-US/docs/Web/CSS/
[mdn-html]: https://developer.mozilla.org/en-US/docs/Web/HTML/
[mdn-js]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/