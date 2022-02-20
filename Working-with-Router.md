[[Home]](https://github.com/Bapquad/element5/wiki/) > **Working with Router**
> *This content show you how to work with router in `Router5JS` plugin.*
### Installation
You can use the Plugin `Router5JS`, at [here](https://router5.js.org/).
```
npm install --save router5 router5-plugin-browser
```
### Create a router
After installed the `router5js`, we would create a router for routing the application.
```javascript
import createRouter from 'router5'
import browserPlugin from 'router5-plugin-browser'

const router = createRouter([
    { name: 'home', path: '/' },
    { name: 'play', path: '/play' },
    { name: 'how', path: '/how' },
    { name: 'option', path: '/option' }
]);
router.usePlugin(browserPlugin())
```
### Routing the application
Now, we create a routing for application like as following
```javascript
const route = function(err, state) 
{
  if(state) 
  {
    if(state.name === 'play') 
    {
      //...
    }
  }
}
```
### Navigating the route
We can navigate between routes by using
```javascript
router.navigate('home', route);
```
### Start the router
Then, we must be start the router.
```javascript
router.start('/', route);
```
you can stop the router by using
```javascript
router.stop();
```