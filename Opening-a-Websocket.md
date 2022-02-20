[[Home]](https://github.com/Bapquad/element5/wiki/) > **Opening a Websocket**
> *This content we learn how to open a websocker server and manipulate with socket in Element5JS API.*
### Create new Websocket connect.
You can create new websocket object by using code like as following example.
```javascript
let wsc = request5.OpenSocket("ws://localhost:9898/");
```
### Send the text
You can send to server some texts when connected to websocket server completely.
```javascript
wsc.onOpen((e)=>
{
  wsc.send("Hi! I'm client.");
});
```