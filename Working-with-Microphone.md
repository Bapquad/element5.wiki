[[Home]](https://github.com/Bapquad/element5/wiki/) > **Working with Microphone**
> *This content we learn how to create and use a microphone in Element5JS API.*
### Start a microphone session
You can create microphone work session easily like as following example.
```javascript
let microphone = media5.StartMicrophone((devices, devID) => 
{
  if(devices.length) 
  {
    $("#wrapper").text("Audio Streaming...");
  } 
  else 
  {
    $("#wrapper").text("You don't have any microphone");
  }
});
```