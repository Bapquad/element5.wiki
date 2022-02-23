> *Manipulating with the stylesheets.*
### How to use
First, maybe you must be import `style5` module from package into your application. Let's insert the following line of code into your script file.
```javascript
import {style5} from '@bapquad/element5'
```

### Functions
#### `AddLine`
Creating the style rule element.

**Parameter**
* `selector:string` - A description string in the element query format. Required

**Return**

Returns the style rule object.

**Example**
```javascript
import {style5} from '@bapquad/element5'

let rule = style5.AddLine("#wrapper");

// Print the rule object
console.log(rule);
```
***
#### `AddCss`
Adds the style rule element.

**Parameter**
* `selector:string` - A description string in the element query format. Required

**Return**

Returns the style rule object.

**Example**
```javascript
import {style5} from '@bapquad/element5'

let rule = style5.AddCss("#wrapper");

// Print the rule object
console.log(rule);
```
***
### Class `Rule`
Manipulating the rule object.
#### `AddSelector`
Adds more the selector to the style rule.

**Parameter**
* `selector:string` - A description string in the element query format. Required

**Return**

Returns the style rule object.

**Example**
```javascript
import {style5} from '@bapquad/element5'

let rule = style5.AddCss("#wrapper").AddSelector("#header");

// Print the sub-rule object
console.log(rule);
```
***
#### `AddStyle`
Adds more the style properties to the style rule.

**Parameter**
* `name:string` - The name of style property. Required
* `value:string` - The value of style property. Required

**Return**

Returns the style rule object.

**Example**
```javascript
import {style5} from '@bapquad/element5'

let rule = style5.AddCss("#wrapper");
rule.AddStyle("color", "#000");

// Print the rule object
console.log(rule);
```
***
#### `Css`
Set the CSS property to DOM element. In this case for the company.

**Parameter**
* `name:string` - The name of style property. Required
* `value:string` - The value of style property. Required

**Return**

Returns the style rule object.

**Example**
```javascript
import {style5} from '@bapquad/element5'

let rule = style5.AddCss("#wrapper");
rule.Css("color", "#000");

// Print the rule object
console.log(rule);
```
***
#### `Css`
Sets the CSS style to DOM element. In this case for the company.

**Parameter**
* `styles:object` - The object holds the style properties. Required

**Return**

Returns the style rule object.

**Example**
```javascript
import {style5} from '@bapquad/element5'

let rule = style5.AddCss("#wrapper");
rule.Css({
  color: "#000"
});

// Print the rule object
console.log(rule);
```
***
#### `SetStyle`
Set the CSS property to DOM element. In this case for the company.

**Parameter**
* `name:string` - The name of style property. Required
* `value:string` - The value of style property. Required

**Return**

Returns the style rule object.

**Example**
```javascript
import {style5} from '@bapquad/element5'

let rule = style5.AddCss("#wrapper");
rule.SetStyle("color", "#000");

// Print the rule object
console.log(rule);
```
***
#### `SetStyles`
Sets the CSS style to DOM element. In this case for the company.

**Parameter**
* `styles:object` - The object holds the style properties. Required

**Return**

Returns the style rule object.

**Example**
```javascript
import {style5} from '@bapquad/element5'

let rule = style5.AddCss("#wrapper");
rule.SetStyles({
  color: "#000"
});

// Print the rule object
console.log(rule);
```
***
#### `css`
Set the CSS property to DOM element.

**Parameter**
* `name:string` - The name of style property. Required
* `value:string` - The value of style property. Required

**Return**

Returns the style rule object.

**Example**
```javascript
import {style5} from '@bapquad/element5'

let rule = style5.AddCss("#wrapper");
rule.css("color", "#000");

// Print the rule object
console.log(rule);
```
***
#### `css`
Sets the CSS style to DOM element.

**Parameter**
* `styles:object` - The object holds the style properties. Required

**Return**

Returns the style rule object.

**Example**
```javascript
import {style5} from '@bapquad/element5'

let rule = style5.AddCss("#wrapper");
rule.css({
  color: "#000"
});

// Print the rule object
console.log(rule);
```
***