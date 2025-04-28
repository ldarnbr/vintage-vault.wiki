This document defines the coding standards of ***Group 17*** for the COMP2913 Software Engineering Project. It addresses formatting standards from both aesthetic and functional perspectives for the following languages: HTML, CSS, JavaScript, and Python. To ensure consistency and maintainability of the source code, this guide should be adhered to throughout the project.

## Table of Contents

1. [General Guidelines](#1-general-guidelines)
   - [Line Length](#line-length)
   - [Comments](#comments)
   - [String Specifiers](#string-specifiers)
   - [Spacing](#spacing)
2. [HTML](#2-html)
   - [Structure](#structure)
   - [Formatting](#formatting)
   - [Naming and Attributes](#naming-and-attributes)
3. [CSS](#3-css)
   - [Formatting](#formatting-1)
   - [Naming and Targeting](#naming-and-targeting)
4. [JavaScript](#4-javascript)
   - [Functions and Naming](#functions-and-naming)
   - [Formatting](#formatting-2)
   - [Variable Declerations](#variable-declerations)
   - [JQuery](#jquery)
5. [Python](#5-python)
   - [PEP 8 Standards](#pep-8-standards)
   - [Variable Names](#variable-names)

## 1. General Guidelines

### Line Length
Line lengths will ideally be no more than 79 characters to comply with PEP-8 standards, but may exceed to a maximum of 120 characters if handling expressions difficult to escape (e.g. Regex or long URLs).

### Comments
Commenting is essential in ensuring the readability of code. Comments must focus on the 'why' of the code as opposed to the `what`.
They should not be used on every line to explain code which is already simple to read (e.g. `// Adding two variables together`).

**Example of 'why' focused commenting**
```
// Extends auction duration to handle last second bids
```

**Example of 'what' focused commenting to be avoided**
```
// Adds 10 seconds onto auction duration
```

- **Concise Comments**: Comments should not be unnecessarily long

- **Commented-out Code**: Any code commented out should be removed before committing _unless_ there is an express reason it should remain (e.g. structure for later features)


### String Specifiers
Single quotes should be used for strings, with double quotes used when necessary to escape characters within the string (i.e. `'Hello "World"!'` instead of `"Hello 'World'!"`).

### Spacing
- **Indentation**: In Python use 4 spaces for indentation, otherwise use 2 spaces everywhere else
- No spaces before any `,` or `;`
- Space must not proceed `:` when used for object naming
- Ternary operators should be surrounded by spaces, e.g. `condition ? True : False;`
- Unary operators (e.g. `++ -- !`) should not have following whitespace
- Lines must not have trailing whitespace

## 2. HTML
### Structure
- Each HTML file must start with the document type decleration: `<!DOCTYPE html>` to indicate to the browser that it is written in the latest version of HTML.

- All HTML files must contain the `<head>` and `<body>` elements.

- Within the `<head>` element, the metadata should be contained such as the title and character set.

- Within the `<body>` element, all rendered content should be contained.

- `<script>` imports should generally be at the end of the body element, just before the closing `</body>` tag to ensure the HTML content is fully loaded before any scripts interact with the page.

### Formatting
- All HTML tags should be closed.

- Long sets of attributes should be broken across multiple lines if required for readability.

### Naming and Attributes
- Element and Attribute names should be lowercase.

- Attribute values should be contained in double quotes e.g. `<div class="container">`

- The root `<html>` element must contain the `lang` attribute: `<html lang="en">`

- Provide `alt` attributes for all images for screen readers. e.g. `<img src="example.jpg" alt="example image">`

- Do not use spaces around equals signs.

<br>

More HTML guidelines that are comptaible with this project can be found at https://www.w3schools.com/html/html5_syntax.asp

## 3. CSS
### Formatting
- Styles should be contained in a separate stylesheet, with minimal inline styling where necessary.

- Each class selector should be followed by a space e.g. `.title {}`

- Similar properties should be grouped together for readability.

- Class selectors are always preferred over ID selectors.

- End every decleration with a semicolon.


### Naming and Targeting
- All class names are lowercase and should be as concise as possible.

- Multi-word classes should be separated using hyphens e.g. `.title-container`

- Avoid specifying type selectors such as `div.title-container {}` and instead target the `.title-container` directly.

- Avoid using `!important` unless absolutely necessary.

## 4. JavaScript
### Functions and Naming
- Use camelCase for variable and function names e.g. `calcPayout`
- Arrow functions should be used to shorten code when appropriate (see https://developer.mozilla.org/enUS/docs/Web/JavaScript/Reference/Functions/Arrow_functions)

### Formatting
- Use curly braces around **all** code blocks, including single line statements.

- Use semi-colons at the end of all statements with no preceeding whitespace.

- Long arrays and objects may be formatted as blocks.

Example
```javascript
const exampleArray = [
  "a",
  "b",
  "c",
  "d",
  "e" 
];
```

- Each code block should have a blank line after it.

- No blank lines should be after the opening curly brace or before the closing brace.

Example
```javascript
// Acceptable
function calcSellerPayout(priceSold, sellingRate) {
  return priceSold * (1 - (sellingRate / 100));
}

// Unacceptable
function calcSellerPayout(priceSold, sellingRate) 
{

  return priceSold * (1 - (sellingRate / 100));

}
```

### Variable Declerations

- Use `const` for values that won't be changed.

- Use `let` for values that can change.

- Avoid using `var` as it is outdated.

Generally, this guide follows formatting methods/principles appropriate for ES6 JavaScript, for more details see https://www.w3schools.com/js/js_es6.asp

### JQuery
- Use JQuery over vanilla JavaScript for DOM manipulation when appropriate.
- Avoid executing code before the DOM has loaded by using `$(document).ready(<your function>)`.

- Handle events by explicitly declaring their type with `.on()`.

Example

```javascript
// Acceptable event targeting
$('#element').on('hover', function() {});

// Avoid
$('#element').hover(function() {});
```

- Use the `$` identifier instead of `jQuery()`.

Example

```javascript
// When using JQuery
$('#element').css('width', '15px');

// Avoid
document.getElementById('element').style.width = '15px';
```

- Use `$.ajax()` where possible instead of `$.get()` and `$.post()`.

Example

```javascript
// Using ajax
$.ajax({
  url: '/url',
  method: 'GET',
  success: function(response) {}
});

// Avoid
$.get('/url', function(response) {});
```

Helpful resources for JQuery syntax can be found at: https://www.w3schools.com/Jquery/jquery_syntax.asp

## 5. Python
### PEP 8 Standards
- Ideal line length should be no more than 79 characters.

- Imports should be on separate lines.

### Variable Names
- Use snake_case variable, function and method names.

- Constants should be in UPPERCASE with underscores e.g. ```PLANCK_CONSTANT = 6.62...```

More on PEP 8 https://peps.python.org/pep-0008/