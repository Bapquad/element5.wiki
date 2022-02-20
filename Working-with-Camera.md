[[Home]](https://github.com/Bapquad/element5/wiki/) > **Working with Camera**
> *This content we learn how to create and use a camera in Element5JS API.*
### Create the video tag
First, you need to create a video tag, it will playback your camera.
```javascript
let video = $.create("video#camera");
```
### Create the camera
Next, we create the camera from your list of devices.
```javascript
let camera = media5.StartCamera(video, 220, 320, function(cameras, camID) 
{
  if(cameras.length) 
  {
    content.add(video);
  } 
  else 
  {
    content.text("You don't have any camera");
  }
});
```