Performance depends on the graph size, the graphic renderers, the computer and browser on which the web application runs.

* **Canvas** is supported in all modern browsers. It is a great tradeoff between flexibility and performance. Use it to display up to 5 000 nodes and 8 000 edges.
* **WebGL** needs a graph card and is thus not suitable to all clients, but it unlocks the graph size boundaries. It is great to display large graph withs a layout previously computed (e.g. from [Gephi](http://gephi.github.io/)) because the graphic card memory is loaded only once. Use it to display up to 20 000 nodes and 30 000 edges.
* **SVG** is partially supported and is still under active development. It is great for interactivity and animations but performances drop quickly with the number of displayed items. Use it to display up to 500 nodes and 1 000 edges. Notice that an [SVG export plugin](https://github.com/Linkurious/linkurious.js/tree/linkurious-version/plugins/sigma.exporters.svg) is available to generate files for Inkscape or Adobe Illustrator.

Different kinds of renderers can be mixed, and automatic fallback from WebGL to Canvas makes adoption wider and smoother. With linkurious.js your application is not bound to a specific rendering technology anymore!


### Browser performance

We have observed in general that linkurious.js runs faster on Chrome/Chromium 23+ and Internet Explorer 10+.

### Settings

A simple way to make sigma's manipulation way more fluid is to batch edges rendering, and to prevent edges to be rendered when the scene is moved or dragged. The following settings are dedicated to deal with these questions:

 * **batchEdgesDrawing**
   * Indicates if the edges must be drawn in several frames or in one frame, as the nodes and labels are drawn.
   * type: *boolean*
   * default value: `false`
 * **hideEdgesOnMove**
   * Indicates if the edges must be hidden during dragging and animations.
   * type: *boolean*
   * default value: `false`
 * **canvasEdgesBatchSize**
   * The number of edges to draw per batch in the Canvas renderer when the setting **"batchEdgesDrawing"** is true.
   * type: *number*
   * default value: `500`
 * **webglEdgesBatchSize**
   * The number of edges to draw per batch in the WebGL renderer when the setting **"batchEdgesDrawing"** is true.
   * type: *number*
   * default value: `1000`

Deactivating the hovering features will disable the spatial indexing by the quad trees, thus gaining performance:

 * **enableHovering**
   * If set to `false`, the nodes cannot be hovered.
   * type: *boolean*
   * default value: `true`
 * **enableEdgeHovering**
   * If set to `true`, the edges can be hovered.
   * type: *boolean*
   * default value: `false`

You may deactivate labels:

 * **drawLabels**
   * Determines wether or not the labels should be drawn.
   * type: *boolean*
   * default value: `true`

Finally, you may deactivate edge drawing on highly connected graphs or very large graphs:

 * **drawEdges**
   * Determines wether or not the edges should be drawn.
   * type: *boolean*
   * default value: `true`

### Spatial indexing and the use of `.refresh()`

Everytime the mouse pointer moves, the graphical engine checks whether the pointer is above a visual item to provide real-time feedback to the user by hovering the items. The problem is to find which node(s) or edge(s) visual items the pointer *hits*. A naïve approach is to check every node coordinates and dimensions (assuming the shape is a circle) and every edge coordinates and dimensions (e.g. if the pointer is on the segment or on the bezier curve). The naïve approach doesn't scale of course. The solution is to create and maintain spatial indexes, to index the visual items in 2d regions. The search is thus limited to the closest regions from the pointer position, making search much faster. Many techniques already exist. Sigma implements a [quadtree](http://en.wikipedia.org/wiki/Quadtree) data structure to perform spatial indexing and searching operations.

The rendering engine of Sigma doesn't listen for changes in the graph for performance reasons. You have thus to call the `.refresh()` method of the sigma instance when nodes or edges were added or dropped, or when their coordinates have changed. This method calls the `render` method of each renderer, with the same arguments, but will also check if the renderer has a `process` method, and call it if it exists.
The `.refresh()` method will also trigger the spatial indexing of the nodes if the sigma setting **enableHovering** is `true`, and will trigger the spatial indexing of the edges if **enableEdgeHovering** is `true` (see settings above).

Spatial indexing is a costly process, and you may need to refresh the display when visual variables such as colors, shapes, and icons have changed. In this case, you may pass the option **skipIndexation** to `true` to the method to avoid updating the spatial indexes as follows:

```js
sigmaInstance.refresh({skipIndexation: true});
```

You may tune quad tree settings to increase indexing speed:

 * **nodeQuadtreeMaxLevel**
   * Max height of the node quad tree.
   * type: *number*
   * default value: `4`

 * **edgeQuadtreeMaxLevel**
   * Max height of the edge quad tree.
   * type: *number*
   * default value: `4`

Decrease `nodeQuadtreeMaxLevel` and `edgeQuadtreeMaxLevel` for small graphs (e.g. < 1000 nodes and 1000 edges), or increase them (up to 8) for large graphs.

### WebGL vs Canvas vs SVG

* **Canvas** is supported in all modern browsers. It is a great tradeoff between flexibility and performance. We recommend to display up to 5 000 nodes and 8 000 edges with this technology.
* **WebGL** needs a graph card and is thus not suitable to all clients, but it unlock the graph size boundaries. It is great to display large graph withs a layout previously computed (e.g. from [Gephi](http://gephi.github.io/)) because the graphic card memory is loaded only once. We recommend to display up to 20 000 nodes and 30 000 edges with this technology.
* **SVG** is partially supported and is still under active development. It is great for interactivity and animations but performances drop quickly with the number of displayed items. We recommend to display up to 500 nodes and 1 000 edges with this technology. Notice that an [SVG export plugin](https://github.com/Linkurious/sigma.js/tree/linkurious-version/plugins/sigma.exporters.svg) is available to generate files for Inkscape or Adobe Illustrator.

See the [[Compatibility table]] of renderers and plugins.

### WebGL optimizations

##### Edge Renderers

- `tapered`: fastest rendering because it is a single triangle instead of two triangles for the `line` renderer.

### Canvas optimizations

##### Minimize the canvas size

Size matters for performance: the bigger the higher number of pixels to render. Try to reduce the width and height of the sigma container as small as possible.

##### Do not render node images and icons

Node images and icons makes rendering slower. Use node shapes instead if possible, see [[Styling]].

##### Render labels faster

If a latin font is used to display labels, approximate the computation of label lengths (used to create label backgrounds and to position labels) with the setting `approximateLabelWidth` to `true`.

##### Deactivate label rendering on layout and on animation

Text rendering is a costly operation. Node text is rendered if the setting `drawLabels` is `true`. Edge text is rendered if the setting `drawEdgeLabels` is `true`. Set them to false while running a layout algorithm or an animation to lower the rendering time.

Examples for the ForceAtlas2 layout in automatic mode, which computes the nodes' positions on background then animates the changes:

```js
sigma.layouts.configForceAtlas2(sigmaInstance, {
    autoStop: true,
    background: true,
    easing: 'cubicInOut'
  })
  .bind('interpolate', function(){
    sigmaInstance.settings('drawLabels', false);
    sigmaInstance.settings('drawEdgeLabels', false);
  })
  .bind('stop', function(){
    sigmaInstance.settings('drawLabels', true);
    sigmaInstance.settings('drawEdgeLabels', true);
    sigmaInstance.refresh({ skipIndexation:true });
});
sigma.layouts.startForceAtlas2();
```

Example for animation:

```js
sigmaInstance.settings('drawLabels', false);
sigmaInstance.settings('drawEdgeLabels', false);

sigma.plugins.animate(
  sigmaInstance,
  {
    x: 'target_x',
    y: 'target_y'
  },
  {
    onComplete: function() {
      sigmaInstance.settings('drawLabels', true);
      sigmaInstance.settings('drawEdgeLabels', true);
      sigmaInstance.refresh({ skipIndexation:true }); // draw labels
    }
  }
);
```

##### Edge Renderers

- `line`: fastest rendering.
- `dashed` and `dotted` lines: slow rendering.
- `curve` and `curvedArrow`: slowest rendering, because of the computation of Bezier curves. They are also harder to index in the quad tree.