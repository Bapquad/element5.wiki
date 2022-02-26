> *Manipulating the AJAX requests.*

For working with request5, you need to import the `request5` module from package.
```javascript
import {request5} from '@bapquad/element5'
```
### Functions
#### `Initialize`
Initializing a request object. This request object is instance of XMLHttpRequest.

**Parameters**
* `url:string` - The url string would be requested to. Required
* `data:object` - The data package would be post. Optional

**Return**

Returns the `XHR` instance.

**Example**
```javascript
import {request5} from '@bapquad/element5'

let xhr = request5.Initialize("http://examples.com");

// Print the XHR object
console.log(xhr);
```
***
#### `Instance`
Creates a new request instance. This request object is instance of `XMLHttpRequest`.

**Parameters**
* `url:string` - The url string would be requested to. Required
* `data:object` - The data package would be post. Optional

**Return**

Return the `XHR` instance.

**Example**
```javascript
import {request5} from '@bapquad/element5'

let xhr = request5.Instance("http://examples.com");

// Print the XHR
console.log(xhr);
```
***
#### `Connect`
Initializing a new request instance then make a request to url. This request object is instance of `XMLHttpRequest`.

**Parameters**
* `url:string` - The url string would be requested to. Required
* `callback:function` - The event handle occurs when a request has completely loaded. Required
* `data:object` - The data package would be post. Optional

**Return**

Return the `XHR` instance.

**Example**
```javascript
import {request5} from '@bapquad/element5'

let xhr = request5.Connect("http://examples.com", function()
{
  // do something ...
});

// Print the XHR
console.log(xhr);
```
***
#### `LoadVariables`
Initializing a new request instance then make a request to url. This request object is instance of `XMLHttpRequest` and extended by a object called `DataModifier`.

**Parameters**
* `url:string` - The url string would be requested to. Required
* `callback:function` - The event handle occurs when a request has loaded completely. Required
* `data:object` - The data package would be post. Optional

**Return**

Return the `XHR` instance.

**Example**

We have a file at the location: *`http://example.com/variables.txt`*
```
username=Paul&career=Developer&age=21
```
And the our *`script.js`*
```javascript
import {request5} from '@bapquad/element5'

let xhr = request5.LoadVariables("http://examples.com/variables.txt", function()
{
  // do something ...
});

// Print the XHR
console.log(xhr);
```
***
#### `OpenSocket`
Open a connect to the websocket server.

**Parameter**
* `url:string` - The URL of socket server. Required

**Return**

Returns the `SocketModifier` instance.

**Example**
```javascript
import {request5} from '@bapquad/element5'

let wsc = request5.OpenSocket("ws:localhost:4000/");

console.log(wsc);
```
***
### XHR Modifiers
Manages the XHR instance object.
#### `Connect`
Make a connect to a given request url.

**Parameter**
* `sync:object` - A flag specifies whether be or not wait the response. Default, it is `true` value.

**Return**

Returns the self `XHR` instance.

**Example**
```javascript
import {request5} from '@bapquad/element5'

let xhr = request5.Initialize("http://examples.com/variables.txt");
xhr.Connect();

// Print the XHR object
console.log(xhr);
```
***
#### `Abort`
Aborts a connect.

**Parameter**
* Has no parameter.

**Return**

Returns the self `XHR` instance.

**Example**
```javascript
import {request5} from '@bapquad/element5'

let xhr = request5.LoadVariables("http://examples.com/variables.txt");
xhr.Abort();

// Print the XHR object
console.log(xhr);
```
***
#### `onAbort`
Attachs an abort event handle. This handle occurs when the connecting has been abort.

**Parameter**
* `handle:function` - The function handle is excuted when the event fires. Required

**Return**

Returns the self `XHR` instance.

**Example**
```javascript
import {requet5} from '@bapquad/element5'

let xhr = request5.LoadVariables("http://examples.com/variables.txt");
xhr.onAbort(function(e)
{
  // do something...
});

// Print the XHR object
console.log(xhr);
```
***
#### `onCancel`
Attachs a cancel event handle. This handle occurs when the connecting has been cancel.

**Parameter**
* `handle:function` - The function handle is excuted when the event fires. Required

**Return**

Returns the self `XHR` instance.

**Example**
```javascript
import {requet5} from '@bapquad/element5'

let xhr = request5.LoadVariables("http://examples.com/variables.txt");
xhr.onCancel(function(e)
{
  // do something...
});

// Print the XHR object
console.log(xhr);
```
***
#### `onError`
Attachs an error event handle. This handle occurs when the connection meet an error.

**Parameter**
* `handle:function` - The function handle is excuted when the event fires. Required

**Return**

Returns the self `XHR` instance.

**Example**
```javascript
import {request5} from '@bapquad/element5'

let xhr = request5.LoadVariables("http://examples.com/variables.txt");
xhr.onError(function(e)
{
  // do something...
});

// Print the XHR object
console.log(xhr);
```
***
#### `onFail`
Attachs a fail event handle. This handle occurs when the connection meet a request problem.

**Parameter**
* `handle:function` - The function handle is excuted when the event fires. Required

**Return**

Returns the self `XHR` instance.

**Example**
```javascript
import {request5} from '@bapquad/element5'

let xhr = request5.LoadVariables("http://examples.com/variables.txt");
xhr.onFail(function(e)
{
  // do something...
});

// Print the XHR object
console.log(xhr);
```
***
#### `onStart`
Attachs a start event handle. This handle occurs when the connecting has been started.

**Parameter**
* `handle:function` - The function handle is excuted when the event fires. Required

**Return**

Returns the self `XHR` instance.

**Example**
```javascript
import {request5} from '@bapquad/element5'

let xhr = request5.LoadVariables("http://examples.com/variables.txt");
xhr.onStart(function(e)
{
  // do something...
});

// Print the XHR object
console.log(xhr);
```
***
#### `onLoad`
Attachs a load event handle. This handle occurs when the connecting had loaded completely.

**Parameter**
* `handle:function` - The function handle is excuted when the event fires. Required

**Return**

Returns the self `XHR` instance.

**Example**
```javascript
import {request5} from '@bapquad/element5'

let xhr = request5.LoadVariables("http://examples.com/variables.txt");
xhr.onLoad(function(e)
{
  // do something...
});

// Print the XHR object
console.log(xhr);
```
***
#### `onComplete`
Attachs a load event handle. This handle occurs when the connecting had loaded completely.

**Parameter**
* `handle:function` - The function handle is excuted when the event fires. Required

**Return**

Returns the self `XHR` instance.

**Example**
```javascript
import {request5} from '@bapquad/element5'

let xhr = request5.LoadVariables("http://examples.com/variables.txt");
xhr.onComplete(function(e)
{
  // do something...
});

// Print the XHR object
console.log(xhr);
```
***
#### `onFinish`
Attachs a finish event handle. This handle occurs when the connecting had finished completely.

**Parameter**
* `handle:function` - The function handle is excuted when the event fires. Required

**Return**

Returns the self `XHR` instance.

**Example**
```javascript
import {request5} from '@bapquad/element5'

let xhr = request5.LoadVariables("http://examples.com/variables.txt");
xhr.onFinish(function(e)
{
  // do something...
});

// Print the XHR object
console.log(xhr);
```
***
#### `onProgress`
Attachs a progress event handle. This handle occurs when the connecting has been on the request progress.

**Parameter**
* `handle:function` - The function handle is excuted when the event fires. Required

**Return**

Returns the self `XHR` instance.

**Example**
```javascript
import {request5} from '@bapquad/element5'

let xhr = request5.LoadVariables("http://examples.com/variables.txt");
xhr.onProgress(function(e)
{
  // do something...
});

// Print the XHR object
console.log(xhr);
```
***
#### `onStateChange`
Attachs a state change event handle. This handle occurs when the connecting has changed the request state.

**Parameter**
* `handle:function` - The function handle is excuted when the event fires. Required

**Return**

Returns the self `XHR` instance.

**Example**
```javascript
import {request5} from '@bapquad/element5'

let xhr = request5.LoadVariables("http://examples.com/variables.txt");
xhr.onStateChange(function(e)
{
  // do something...
});

// Print the XHR object
console.log(xhr);
```
***
#### `onTimeout`
Attachs a timeout event handle. This handle occurs when the connecting has meet the time off.

**Parameter**
* `handle:function` - The function handle is excuted when the event fires. Required

**Return**

Returns the self `XHR` instance.

**Example**
```javascript
import {request5} from '@bapquad/element5'

let xhr = request5.LoadVariables("http://examples.com/variables.txt");
xhr.onTimeout(function(e)
{
  // do something...
});

// Print the XHR object
console.log(xhr);
```
***
### Data Modifiers
Manipulating the loaded data.
#### `ReadVariables`
Reads data from a plain text.

**Parameter**
* `text:string` - The plain text. Optional

**Return**

Returns the result data.

**Example**
```javascript
import {request5} from '@bapquad/element5'

let xhr = request5.LoadVariables("http://examples.com/variables.txt");
xhr.onLoad(function(e)
{
  // read data;
  let data = e.target.ReadVariables();

  // print the result data
  console.log(data);
});
```
***
#### `ParseJSON`
Reads data from a JSON string.

**Parameter**
* `json:string` - The JSON string. Optional

**Return**

Returns the result data.

**Example**
```javascript
import {request5} from '@bapquad/element5'

let xhr = request5.LoadVariables("http://examples.com/variables.json");
xhr.onLoad(function(e)
{
  // read data;
  let data = event.target.ParseJSON();

  // print the result data
  console.log(data);
});
```
***
#### `ReadJSON`
Reads data from a JSON string.

**Parameter**
* `json:string` - The JSON string. Optional

**Return**

Returns the result data.

**Example**
```javascript
import {request5} from '@bapquad/element5'

let xhr = request5.LoadVariables("http://examples.com/variables.json");
xhr.onLoad(function(e)
{
  // read data;
  let data = event.target.ReadJSON();

  // print the result data
  console.log(data);
});
```
***
### Socket Modifiers
Manipulating the web socket client.
#### `Remove`
Removes a message event handle.

**Parameter**
* `message:function` - The event handle. Required

**Return**

Returns the self `SocketModifier` instance.

**Example**
```javascript
import {request5} from '@bapquad/element5'

function message(e) 
{
  console.log(e.data);
}

let wsc = request5.OpenSocket("ws://localhost:4000");
wsc.onMessage(message);
wsc.Remove(message);
```
***
#### `Get`
Gets the message data when websocket send a message.

**Parameter**
* `callback:function` - The callback function which gets the data. Required

**Return**

Returns the self `SocketModifier` instance.

**Example**
```javascript
import {request5} from '@bapquad/element5'

let wsc = request5.OpenSocket("ws://localhost:4000");
wsc.Get((data) => {
  console.log("Received: " + data);
});
```
***
#### `Post`
Post data to websocket server.

**Parameter**
* `data:any` - The send data. Required

**Return**

Returns the self `SocketModifier` instance.

**Example**
```javascript
import {request5} from '@bapquad/element5'

let wsc = request5.OpenSocket("ws://localhost:4000");
wsc.onOpen((event) => {
  wsc.Post("Hi! WebSocket server");
});
```
***
#### `Close`
Close the connection to websocket server.

**Parameter**
* Has no parameter.

**Return**

Returns the self `SocketModifier` instance.

**Example**
```javascript
import {request5} from '@bapquad/element5'

let wsc = request5.OpenSocket("ws://localhost:4000");
wsc.onClose((event) => {
  console.log("The connection to websocket had closed");
});
wsc.Close();
```
***
#### `onOpen`
Fires the callback function when the request open completely a websocket server.

**Parameter**
* `callback:function` - The callback function is called when the event occurs. Required

**Return**

Returns the self `SocketModifier` instance.

**Example**
```javascript
import {request5} from '@bapquad/element5'

let wsc = request5.OpenSocket("ws://localhost:4000");
wsc.onOpen((event) => {
  console.log("Completely Connected");
});
```
***
#### `onMessage`
Fires the callback function when the request receives new message from websocket server.

**Parameter**
* `callback:function` - The callback function is called when the event occurs. Required

**Note**: This event can add more `message` events.

**Return**

Returns the self `SocketModifier` instance.

**Example**
```javascript
import {request5} from '@bapquad/element5'

let wsc = request5.OpenSocket("ws://localhost:4000");
wsc.onMessage((event) => {
  console.log(event.data);
});
```
***
#### `onError`
Fires the callback function when an error occurs on the websocket server.

**Parameter**
* `callback:function` - The callback function is called when the event occurs. Required

**Return**

Returns the self `SocketModifier` instance.

**Example**
```javascript
import {request5} from '@bapquad/element5'

let wsc = request5.OpenSocket("ws://localhost:4000");
wsc.onError((event) => {
  console.error("WebSocket error observed:", event);
});
```
***
#### `onClose`
Fires the callback function when the request close a connection from websocket server.

**Parameter**
* `callback:function` - The callback function is called when the event occurs. Required

**Return**

Returns the self `SocketModifier` instance.

**Example**
```javascript
import {request5} from '@bapquad/element5'

let wsc = request5.OpenSocket("ws://localhost:4000");
wsc.onClose((event) => {
  console.log("The connection had closed");
});
wsc.Close();
```
***