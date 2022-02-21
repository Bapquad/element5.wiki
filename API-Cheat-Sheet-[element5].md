> *Manipulating with DOM elements.*
### Parameters
* `selector:string` a selector string. If selected DOM elements isn't exist, it creates DOM elements.
* `limit:number` number of DOM elements would be created. If selected DOM elements isn't exist, it creates DOM elements with this param. It is 10 value defaultly.
### Return
Retrieves exist DOM elements or if it doesn't exist, creates and returns DOM elements.
### Example
```javascript
import {element5 as $} from '@bapquad/element5'

let dom = $("#wrapper");

// Print the dom
console.log(dom);
```
In above example, we use `#wrapper` string like as a selector of DOM element.
### Functions
#### `Create`
Create new a DOM element.

**Parameter**
* `selector:string` - A description string in the element query format. *Required*

**Return**

Returns the DOM element.


**Example**
```javascript
import {element5 as $} from '@bapquad/element5'

let header = $.create("div#header");

// Print the created DOM
console.log(header);
```
***
#### `GetBody`
Receives the body element.

**Parameter**
* Has no parameter.

**Return**

Returns the DOM element of body tag.

**Example**
```javascript
import {element5 as $} from '@bapquad/element5'

let body = $.GetBody();

// Print the body element
console.log(body);
```
***
#### `GetWindow`
Retrieves the window element.

**Parameter**
* Has no parameter.

**Return**

Returns the window object.

**Example**
```javascript
import {element5 as $} from '@bapquad/element5'

let wind = $.GetWindow();

// Print the window object
console.log(wind);
```
***
#### `MountDevice`
Mounts the media device specification which your apps implements with.

**Parameter**
* `description:object` - The description object describies the media device. Required

**Return**

Returns the device description object.

**Example**
```javascript
import {element5 as $, bom5} from '@bapquad/element5'

let mobile400 = $.MountDevice({
  deviceOption: '',
  deviceType: 'screen',
  features: [ 'max-width:399px' ],
  producted: false
});
mobile400.Effects("#ttl").css('background', 'red');
```
***
#### `Extends`
Allow extends to add more functions for DOM element. Note, it helps to extends, but it isn't help to override.

**Parameter**
* `extensions:object` - The list of extensions contains the mothods used to manipulate on the DOM elements. Required

**Return**

Returns the void value.

**Example**
```javascript
import {element5 as $} from '@bapquad/element5'

$.extends({
  sayHello: function()
  {
    console.log( 'Hello! I'm an element.' )
  }
});
let dom = $.create("header#header");

dom.sayHello();
```
***
### Climb Modifiers
Climbing the tree of DOM elements
#### `Find`
Finds the elements which be inside.

**Parameter**
* `selector:string` - A selector string for searching. Required

**Return**

Returns the DOM element(s).

**Example**
```javascript
import {element5 as $} from '@bapquad/element5'

let el = $("#wrapper");
let result = el.Find(".menu-item");

// Print the find result
console.log(result);
```
***
#### `FirstChild`
Finds the first children element of DOM element.

**Parameter**
* Has no parameter.

**Return**

Returns the DOM element(s).

**Example**
```javascript
import {element5 as $} from '@bapquad/element5'

let el = $("#wrapper");
let dom = el.FirstChild();

// Print the first child
console.log(dom);
```
***
#### `Next`
Retrieves the next sibling DOM element.

**Parameter**
* Has no parameter.

**Return**

Returns the DOM element.

**Example**
```javascript
import {element5 as $} from '@bapquad/element5'

let el = $("#wrapper");
let dom = el.Next();

// Print the next element
console.log(dom);
```
***
#### `Prev`
Retrieves the previous sibling dom element.

**Parameter**
* Has no parameter.

**Return**

Returns the DOM element.

**Example**
```javascript
import {element5 as $} from '@bapquad/element5'

let el = $("#wrapper");
let dom = el.Prev();

// Print the previous element
console.log(dom);
```
***
#### `Parent`
Retrieves the result parent DOM element.

**Parameter**
* Has no parameter.

**Return**

Returns the DOM element.

**Example**
```javascript
import {element5 as $} from '@bapquad/element5'

let el = $("#wrapper");
let dom = el.Parent();

// Print the parent element
console.log(dom);
```
***
#### `Parents`
Finds the parent DOM element described by selector.

**Parameter**
* `selector:string` - A selector string for searching. Required

**Return**

Returns the DOM element(s).

**Example**
```javascript
import {element5 as $} from '@bapquad/element5'

let el = $(".item");
let dom = el.Parents("#list");

// Print the dom element
console.log(dom);
```
***
### Style Modifiers
Making stylesheet with DOM element.
#### `css`
Set css to DOM elements.

**Parameter**
* `styles:object` - The object holds style. Required

**Return**

Returns the self DOM element.

**Example**
```javascript
import {element5 as $} from '@bapquad/element5'

let el = $("#wrapper .layout");
el.css({
  color: "#000",
  background: "#fff"
});
```
***
#### `css`
Set css to DOM elements with key and value of style property.

**Parameters**
* `property:string` - The name of style property. Required
* `value:string` - The value of style property. Required

**Return**

Returns the self DOM element.

**Example**
```javascript
import {element5 as $} from '@bapquad/element5'

let el = $("#wrapper .layout");
el.css("color", "#000");
el.css("background", "#fff");
```
***
#### `Css`
Set the css to company of DOM elements.

**Parameter**
* `styles:object` - The object holds style. Required

**Return**

Returns the self DOM element.

**Example**
```javascript
import {element5 as $} from '@bapquad/element5'

let el = $("#wrapper .layout");
el.Css({
  color: "#000",
  background: "#fff"
});
```
***
#### `Css`
Set the css to company of DOM elements with key and value of style property.

**Parameters**
* `property:string` - The name of style property. Required
* `value:string` - The value of style property. Required

**Return**

Returns the self DOM element.

**Example**
```javascript
import {element5 as $} from '@bapquad/element5'

let el = $("#wrapper .layout");
el.Css("color", "#000");
el.Css("background", "#fff");
```



***
#### `AddContext`
Add the context which these DOM elements maybe inside the self style selector.

**Parameter**
* `context:string` - The string presents the context query. Required

**Return**

Returns the self DOM element(s).

**Example**
```javascript
import {element5 as $} from '@bapquad/element5'

let el = $("#wrapper");
el.AddContext(".container");
```