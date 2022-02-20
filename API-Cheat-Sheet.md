## Namespace `element5`
> *Manipulating with DOM elements.*
### Parameters
* `target:string` a selector string. If selected DOM elements isn't exist, it creates DOM elements.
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
### Functions
***
#### Function `Create`
`Create(selector:string)` - Create new a DOM element.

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
#### Function `GetBody`
`GetBody()` - Receives the body element.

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
#### Function `GetWindow`
`GetWindow()` - Retrieves the window element.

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




## Namespace `style5`
## Namespace `timeline5`
## Namespace `motion5`
## Namespace `media5`
## Namespace `request5`
## Namespace `bom5`
## Namespace `store5`
## Namespace `geo5`
## Namespace `solution5`