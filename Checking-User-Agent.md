[[Home]](https://github.com/Bapquad/element5/wiki/) > **Checking User Agent**
> *This content we learn how to check the user's browser and user's device in Element5JS API.*
### Investigate your browsers
You can investigate your browser that which is type such that Google Chrome, Safari or Microsoft Edge, etc...
```javascript
import {bom5} from '@bapquad/element5'

if(bom5.Browser.IsOpera) 
{
  $("#wrapper").add($.create("p").text("Your browser is Opera").css("color", "green"));
}
else 
{
  $("#wrapper").add($.create("p").text("Your browser isn't Opera"));
}
```
### Investigate your devices
You can investigate your device that which is operation, mobile or tablet, ect...
```javascript
import {bom5} from '@bapquad/element5'

if(bom5.Device.IsAndroid) 
{
  $("#wrapper").add($.create("p").text("Device is Android").css("color", "green"));
} 
else 
{
  $("#wrapper").add($.create("p").text("Device isn't Android"));
} 
```

