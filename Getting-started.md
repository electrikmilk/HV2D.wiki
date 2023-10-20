## Hello, world

You start your game by importing the `init()` function and giving it a configuration object and callback function to
call once the engine has set up the HTML body and canvas.

```javascript
import {init} from "./engine/init.js";

window.onload = () => {
    init({}, () => {
        // engine is ready.
        // ...
    });
};
```

### Drawing shapes and images

Drawing objects on the canvas is simple. Simply create a sprite, and give it a background color, size, etc.

```javascript
import {Sprite} from "./engine/sprite.js";

new Sprite({
    background: 'red',
    width: 100,
    height: 100
});
```