> *Creates animation elements.*
### Functions
#### `Sprite`
Creates new a sprite element.

**Parameters**
* `width:number` - The width of the sprite. Required
* `height:number` - The height of the sprite. Required
* `image:string` - The image of the sprite. Required

**Return**

Returns the new `Sprite` instance.

**Example**
```javascript
import {element5 as $, motion5} from '@bapquad/element5'

let sprite = motion5.Sprite(50, 45,"/images/sprite.png");
let player = $.Create("p#player");

// Apply the sprite to player
sprite.Effect(player);
```
***
#### `Scroll`
Creates new a scroller element.

**Parameters**
* `width:number` - The width of the scroller. Required
* `height:number` - The height of the scroller. Required
* `image:string` - The image of the scroller. Required

**Return**

Returns the new `Scroll` instance.

**Example**
```javascript
import {element5 as $, motion5} from '@bapquad/element5'

let scroll = motion5.Scroll(50, 45, "/images/sprite.png");
let city = $.Create("p#city");

// Apply the scroll to city
scroll.Effect(city);
```
***
### Class `Sprite`
Manipulating the sprite instance.
#### `Run`
Run a sprite animation with the fps.

**Parameter**
* `fps:number` - The number presents the framerate of the sprite's animation. Default, it is set 30 value.

**Return**

Returns the `Sprite` instance.

**Example**
```javascript
import {element5 as $, motion5} from '@bapquad/element5'

let sprite = motion5.Sprite(50, 45, "/images/sprite.png");
let player = $.Create("p#player");
sprite.Effect(player);

// Run the sprite
player.MotionSprite.Run();
```

### Class `Scroll`
Manipulating the scroller instance.
