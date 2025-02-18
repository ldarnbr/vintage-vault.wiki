## Table of Contents

- [1. Introduction](#1-introduction)
- [2. General Guidelines](#2-general-guidelines)
    - [Line length](#line-length)
    - [Comments](#comments)
    - [Method Documentation](#method-documentation)
    - [Commit Message Structure](#commit-message-structure)
    - [String Specifiers](#string-specifiers)
    - [Spacing](#spacing)
- [3. HTML](#3-html)
    - [Structure](#structure)
    - [Formatting](#formatting)
    - [Naming and Attributes](#naming-and-attributes)
- [4. CSS](#4-css)
    - [Formatting](#formatting-1)
    - [Naming and Targetting](#naming-and-targetting)
- [5. JavaScript](#5-javascript)
    - [Functions and Naming](#functions-and-naming)
    - [Formatting](#formatting-2)
    - [Variable Declarations](#variable-declarations)
- [6. JQuery](#6-jquery)
    - 
    - 
- [7. Python](#6-python)
    - [PEP 8 Standards](#pep-8-standards)
    - [Variable Names](#variable-names)

## 1. Introduction
This document defines the coding standards of ***Group 17*** for the COMP2913 Software Engineering Group Project. It addresses formatting standards from both aesthetic and functional perspectives for the following languages: HTML, CSS, JavaScript and Python. To ensure consistency and maintainability of the source code, this guide should be adhered to throughout the project.
## 2. General Guidelines

### Line length
Line lengths will ideally be no more than 79 characters to comply with PEP-8 standards, but may exceed to a maximum of 120 characters if handling expressions difficult to escape (e.g. Regex or long URL's).

### Comments
Commenting is essential in ensuring the readability of code. Comments must focus on the 'why' of the code as opposed to the `what`.
They should not be used on every line to explain code which is already simple to read (e.g. ```// Adding two variables together```).

***Example of 'why' focused commenting***
```
// Extends auction duration to handle last second bids
```

***Example of 'what' focused commenting to be avoided***
```
// Adds 10 seconds onto auction duration
```

- **Concise Comments**: Comments should not be unnecessarily long

- **Commented-out Code**: Any code commented out should be removed before committing _unless_ there is an express reason it should remain (e.g. structure for later features)

- **Long Comments**: Multi-line comments should be included in comment blocks rather than multiple
in line comments e.g. ```/* */ vs //```

#### Function Documentation

Functions, Methods and Classes should have a comment block to explain their purpose, parameters and the return value(s).

For JavaScript, the JSDoc format should be adopted (see more information here https://jsdoc.app/about-getting-started):
```javascript
/**
 * Calculates the seller payment after selling fees deducted.
 * @param {number} priceSold - The price the item sold for.
 * @param {number} sellingRate - The percentage cut returned to auction site.
 * @returns {number} The total payout to the seller after fees in GBP.
 */

function calcSellerPayout(priceSold, sellingRate) {
  return priceSold * (1 - (sellingRate / 100));
}
```

For Python, the docstring format should be adopted (more on this can be found at https://www.geeksforgeeks.org/python-docstrings/)
```python
def calc_seller_payout(price_sold: float, selling_rate: float) -> float:
    """
    Calculates the seller payment after selling fees deducted.

    Parameters:
      price_sold (float): The price the item sold for.
      selling_rate (float): The percentage cut returned to auction site.

    Returns:
      float: The total payout to the seller after fees in GBP.
    """
    return price_sold * (1 - (selling_rate / 100))
```

### Commit Message Structure: 
Work on this project follows the conventional commits structure of explicit commit messages. The general convention is as follows:

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

Where the recommended types are described in the below table:

| Type | Description |
|----------|----------|
| fix | A commit to fix a bug |
| feat | When a new feature has been introduced |
| build | When the build/dependencies have been changed |
| chore | Changes that are routine, that do not change source code or testing such as library imports  |
| docs | Changes to documentation |
| style | Formatting changes that do not alter code functionality e.g. fixing indentation whitespace |
| refactor | Code changes that use a different approach to meet the previous functionality |
| perf | Changes for performance improvements |
| test | Changes to tests |

#### Examples

```
# Commit with no body

docs: corrected spelling of HELLO WORLD
```
```
# Commit message with scope

feat(api): notifications are sent to buyer

```

```
# Commit message with body

chore: drop support for Node 6

Node 6 removed from the build process. Removed 
obselete dependencies.

Reviewed-by: username
```

More information on conventional commits and associated benefits on the official website:
https://www.conventionalcommits.org/en/v1.0.0/#summary


### String Specifiers
Single quotes should be used for strings, with double quotes used when necessary to escape characters within the string.

### Spacing
- **Indentation**: In Python use 4 spaces for indentation, otherwise use 2 spaces
- No spaces before any ```,``` or ```;```
- Space must not proceed ```:``` when used for object naming
- Ternary operators should be surrounded by spaces, e.g. ```condition ? True : False;```
- Unary operators (e.g. ```++ -- !```) should not have following whitespace
- Lines must not have trailing whitespace
- The end of each file should have a new line

## 3. HTML
### Structure
- Each HTML file must start with the document type decleration: ```<!DOCTYPE html>``` to indicate to the browser that it is written in the latest version of HTML.

- All HTML files must contain the ```<head>``` and ```<body>``` elements.

- Within the ```<head>``` element, the metadata should be contained such as the title, author and chracter set.

- Within the ```<body>``` element, all rendered content should be contained.

- ```<script>``` imports must be at the end of the body element, just before the closing ```</body>``` tag to ensure the HTML 
content is fully loaded before any scripts interact with the page.

### Formatting
- All HTML tags should be closed.

- Indentation is 2 spaces.

- Long sets of attributes should be broken across multiple lines if required for readability.

### Naming and Attributes
- Element and Attribute names should be lowercase.

- Attribute values should be contained in double quotes e.g. ```<div class="container">```

- The root ```<html>``` element must contain the lang attribute: ```<html lang="en">```

- Provide alt attributes for all images for screen readers. e.g. ```<img src="example.jpg" alt="example image">```

- Do not use spaces around equals signs.

<br>

More HTML guidelines that are comptaible with this project can be found at https://www.w3schools.com/html/html5_syntax.asp

## 4. CSS
### Formatting
- Styles should be contained in a separate stylesheet, with minimal inline styling where necessary.

- Each class selector should be followed by a space e.g. ```.title {}```

- Similar properties should be grouped together for readability.

- ID selectors are not to be used, class selectors are always preferred.

- End every decleration with a semicolon.


- Separate selectors on new lines

Example:
```css
h1,
h2,
h3 {
  /* Styles here */
}
```

### Naming and Targeting
- All class names are lowercase and should be as concise as possible.

- Multi-word classes should be separated using hyphens e.g. ```.title-container```

- Avoid specifying type selectors such as ```div.title-container {}``` and instead target the ```.title-container```
directly.

- Avoid using !important.

## 5. JavaScript
### Functions and naming
- Use camelCase for variable and function names e.g. ```calcPayout```
- Arrow functions should be used to shorten code when appropriate (see https://developer.mozilla.org/enUS/docs/Web/JavaScript/Reference/Functions/Arrow_functions)


### Formatting
- Use curly braces around all code blocks, including single line statements.

- Use semi-colons at the end of all statements with no preceeding whitespace.

- All blocks should be indented using 2 spaces.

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

- Each code block must have a blank line after it.

- No blank lines should be after the opening curly brace or before the closing brace.

Example
```javascript
// Acceptable
function calcSellerPayout(priceSold, sellingRate) {
  return priceSold * (1 - (sellingRate / 100));
}

// Unacceptable
function calcSellerPayout(priceSold, sellingRate) {

  return priceSold * (1 - (sellingRate / 100));

}
```

- Block comments must start with a * and be in line with the asterisk on the previous line.
A space should follow each asterisk.

Example

```javascript
/*
 * This is an example of how
 * to block comment in JavaScript.
 * /

// This is another example of commenting.
```

### Variable Declerations

- Use const decleration for values that won't be changed.

- Use let for values that can change.

- Avoid using var as it is outdated.

Generally, this guide follows formatting methods/principles appropriate for ES6 JavaScript, for more details see https://www.w3schools.com/js/js_es6.asp

## 6. JQuery
- Avoid executing code before the DOM has loaded by using ```$(document).ready(<your function>)```.

- Handle events by explicitly declaring their type with ```.on()```

Example

```javascript
// Acceptable event targeting
$('#element').on('hover', function() {});

// Avoid
$('#element').hover(function() {});
```

- Use the ```$``` identifier instead of ```jQuery()```.

- If JQuery is used, prioritise JQuery targeting over native JavaScript.

Example

```javascript
// When using JQuery
$('#element').css('width', '15px');

// Avoid
document.getElementById('element').style.width = '15px';
```

- Use ```$.ajax()``` where possible instead of ```$.get()``` and ```$.post()```.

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

## 7. Python
### PEP 8 Standards
- Ideal line length should be no more than 79 characters.

- Surround function and class definitions with two blank lines.

- Surround methods in a class by one blank line.

- Imports should be on separate lines.

More on PEP 8 https://peps.python.org/pep-0008/

### Variable names
- Use snake_case variable, function and method names.

- Constants should be in UPPERCASE with underscores e.g. ```PLANCK_CONSTANT = 6.62...```