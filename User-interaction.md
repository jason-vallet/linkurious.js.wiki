### Zoom and pan

Zoom in and out by scrolling or double-click. Pan by dragging the stage. Hover on nodes and edges, and using the mouse.

![Zoom and pan](https://github.com/Linkurious/linkurious.js/wiki/media/zoom-and-pan.gif)

Adjust the **level of details** according to the size of nodes and edges so that you see only the graph when zooming out, and get more details when zooming in. For instance the labels are displayed of the node size and edge thickness is above a given threshold, see the [example code](https://github.com/Linkurious/linkurious.js/blob/develop/examples/edge-renderers.html):

![Level of details](https://github.com/Linkurious/linkurious.js/wiki/media/level-of-details-edges-labels.gif)

### Hover effects

Change colors and sizes when hovering nodes and edges, for instance the hovered edge is darker and extremities are highlighted:

![Hover](https://github.com/Linkurious/linkurious.js/wiki/media/hover-edge.png)

### Select nodes and edges

Select and deselect single nodes and edges. Hold the <kbd>spacebar</kbd> key to select [multiple nodes and edges](https://github.com/Linkurious/linkurious.js/tree/develop/plugins/sigma.plugins.select). You may also select multiple nodes with the [lasso tool](https://github.com/Linkurious/linkurious.js/tree/linkurious-version/plugins/sigma.plugins.lasso).

[Drag nodes](https://github.com/Linkurious/linkurious.js/tree/develop/plugins/sigma.plugins.dragNodes) using the mouse.

Bind any key combinations, and control the camera zoom and position with the [keyboard](https://github.com/Linkurious/linkurious.js/tree/develop/plugins/sigma.plugins.keyboard).

#### Lasso select plugin examples
![Lasso](https://github.com/Linkurious/linkurious.js/wiki/media/lasso.gif)

![Lasso LK](https://github.com/Linkurious/linkurious.js/wiki/media/lasso-lk.gif)

### Drag nodes

Drag selected nodes using the mouse with the [dragNodes](https://github.com/Linkurious/linkurious.js/tree/develop/plugins/sigma.plugins.dragNodes) plugin. Combined with a lasso selection like in the following example, it provides an intuitive experience to the users:

![Drag](https://github.com/Linkurious/linkurious.js/wiki/media/drag-multiple-nodes.gif)

### Display information and actions on nodes and edges

Use the [[tooltips]] plugin to bind contextual menus to nodes, edges and stage using `click`, `right-click` or `double-click` events.