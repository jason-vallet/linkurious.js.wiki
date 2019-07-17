Locate nodes and edges in the visualization by animating the camera to move above the specified elements.

[Learn the API here.](https://github.com/Linkurious/linkurious.js/tree/develop/plugins/sigma.plugins.locate)

#### How to adjust the camera for the nodes to fit the canvas?

If the sigma setting `autoScale` is set to `true`, please use the following snippet to reset the camera:

```js
sigmaInstance.camera.goTo({
    x: 0,
    y: 0,
    angle: 0,
    ratio: 1
});
```

Alternatively, you may animate the zoom and position of the camera as follows:

```js
sigma.misc.animation.camera(
  sigmaInstance.camera, 
  {
    x: 0,
    y: 0,
    angle: 0,
    ratio: 1
  }, 
  {duration: sigmaInstance.settings('animationsTime') || 300}
);
```

If the sigma setting `autoScale` is set to `false`, please use the `.center()` method of the plugin.