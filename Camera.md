The camera object contains the following properties:
* `x`: the X position (default: `0`)
* `y`: the Y position (default: `0`)
* `ratio`: the zoom ratio (default: `1`)
* `angle`: the rotation angle (default: `0`)

A default camera is provided by Sigma. You may set multiple cameras and bind them to renderers. See the [[Public API]] to learn more.

Two core methods provide basic features to manipulate a specified camera:
* [sigma.classes.camera.goTo](https://github.com/Linkurious/linkurious.js/blob/develop/src/classes/sigma.classes.camera.js#L50): update the camera in a single frame.
* [sigma.misc.animation.camera](https://github.com/Linkurious/linkurious.js/blob/develop/src/misc/sigma.misc.animation.js#L47): update the camera in multiple frames (i.e. animation).

The [sigma.plugins.locate](https://github.com/Linkurious/linkurious.js/tree/develop/plugins/sigma.plugins.locate) plugin provides higher level methods such as focusing on a set of nodes.

### Move to the specified coordinates

Set camera to the coordinates {x:100px, y:100px}:

```js
sigma.misc.animation.camera(sigmaInstance.camera, { x:100, y:100 });
```

### Move to the right

```js
var cam = sigmaInstance.camera;

sigma.misc.animation.camera(cam, { 
  x:cam.x + 100, 
  y:cam.y 
});
```
### Move to a specified node

```js
var n = sigmaInstance.graph.nodes('n0');

sigma.misc.animation.camera(
  sigmaInstance.camera, 
  {
    x: n[s.camera.readPrefix + 'x'], 
    y: n[s.camera.readPrefix + 'y'],
    ratio: 1
  }, 
  { duration: sigmaInstance.settings('animationsTime') }
);
```

### Rotate the camera

Rotate the camera to 180 degrees:

```js
sigma.misc.animation.camera(sigmaInstance.camera, { angle:180 });
```

### Zoom in and out

```js
var cam = sigmaInstance.camera;

// Zoom out - single frame :
cam.goTo({
  ratio: cam.ratio * cam.settings('zoomingRatio')
});

// Zoom in - single frame :
cam.goTo({
  ratio: cam.ratio / cam.settings('zoomingRatio')
});

// Zoom out - animation :
sigma.misc.animation.camera(cam, {
  ratio: cam.ratio * cam.settings('zoomingRatio')
}, {
  duration: sigmaInstance.settings('animationsTime')
});

// Zoom in - animation :
sigma.misc.animation.camera(cam, {
  ratio: cam.ratio / cam.settings('zoomingRatio')
}, {
  duration: sigmaInstance.settings('animationsTime')
});
```


### Reset camera


```js
sigma.misc.animation.camera(
  sigmaInstance.camera, 
  {
    x: 0, 
    y: 0,
    ratio: 1
  }, 
  { duration: sigmaInstance.settings('animationsTime') }
);
```
