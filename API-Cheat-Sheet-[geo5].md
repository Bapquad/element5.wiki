> *Working with GPS on web technology.*

For using the `geo5` module, let's import this module like as following line.
```javascript
import {geo5} from '@bapquad/element5'
```

### Functions
#### `GetPosition`
Retrieves the location of device.

**Parameter**
* Has no parameter.

**Return**

Returns the `geo5` object.

**Example**
```javascript
import {geo5} from '@bapquad/element5'

geo5.onDetect(function(e)
{
  console.log(e.position.coords.latitude);
  console.log(e.position.coords.longitude);
});

let pos = geo5.GetPosition();
console.log(pos);
```
***
#### `GetLocation`
Retrieves the location of device.

**Parameter**
* Has no parameter.

**Return**

Returns the `geo5` object.

**Example**
```javascript
import {geo5} from '@bapquad/element5'

geo5.onDetect(function(e)
{
  console.log(e.position.coords.latitude); 
  console.log(e.position.coords.longitude);
});

let pos = geo5.GetLocation();
console.log(pos);
```
***
#### `GetCurrentPosition`
Retrieves the location of device.

**Parameter**
* Has no parameter.

**Return**

Returns the `geo5` object.

**Example**
```javascript
import {geo5} from '@bapquad/element5'

geo5.onDetect(function(e)
{
  console.log(e.position.coords.latitude); 
  console.log(e.position.coords.longitude);
});

let pos = geo5.GetCurrentPosition();
console.log(pos);
```
***
#### `GetCurrentLocation`
Retrieves the location of device.

**Parameter**
* Has no parameter.

**Return**

Returns the `geo5` object.

**Example**
```javascript
import {geo5} from '@bapquad/element5'

geo5.onDetect(function(e)
{
  console.log(e.position.coords.latitude); 
  console.log(e.position.coords.longitude);
});

let pos = geo5.GetCurrentLocation();
console.log(pos);
```
***
#### `Scan`
Scan the position.

**Parameter**
* Has no parameter.

**Return**

Returns the `geo5` object.

**Example**
```javascript
import {geo5} from '@bapquad/element5'

geo5.onDetect(function(e)
{
  console.log(e.position.coords.latitude); 
  console.log(e.position.coords.longitude);
});

let pos = geo5.Scan();
console.log(pos);
```
***
#### `ScanWith`
Scan current position of the device.

**Parameter**
* `success:function` - The event handle occurs if get location successfully. Required
* `error:function` - The event handle occurs if get location failure. Optional
* `options:object` - The options for scan. Optional

**Return**

Returns the `geo5` object.

**Example**
```javascript
import {geo5} from '@bapquad/element5'

let geo = geo5.ScanWith(function(e)
{
  console.log(e.position.coords.latitude); 
  console.log(e.position.coords.longitude);
});

// Print the geo
console.log(geo);
```
***









#### `Reset`
Resets current position of the device for preparing to search new session.

**Parameter**
* Has no parameter.

**Return**

Returns the `geo5` object.

**Example**
```javascript
import {geo5} from '@bapquad/element5'

let geo = geo5.ScanWith(function(e)
{
  console.log(e.position.coords.latitude);
  console.log(e.position.coords.longitude);
  geo5.Reset();
});

// Print the geo
console.log(geo);
```