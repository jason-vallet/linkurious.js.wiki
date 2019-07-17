Visual variables are handled by [renderers](Rendering). You may develop your own renderers, or use the [custom node renderers](https://github.com/Linkurious/linkurious.js/tree/develop/plugins/sigma.renderers.linkurious) and [custom edge renderers](https://github.com/Linkurious/linkurious.js/tree/develop/plugins/sigma.renderers.customEdgeShapes) provided by the toolkit. Renderers provided by plugins are *monkey patches* of the standard renderers of Sigma. To use a renderer, simply add the files of that renderer into your code.

Manage style configurations and color palettes with the [`sigma.plugins.design`](https://github.com/Linkurious/linkurious.js/tree/develop/plugins/sigma.plugins.design) plugin, see the live example using the `sigma.plugins.design` API below:

![design](https://github.com/Linkurious/linkurious.js/wiki/media/design-live.gif)

### Texts

Text displayed along nodes and edges are called *labels*. [Node label renderers](Settings) are provided by the core and by [the sigma.renderers.linkurious plugin](https://github.com/Linkurious/linkurious.js/tree/develop/plugins/sigma.renderers.linkurious), edge label renderers are provided by the sigma.renderers.linkurious plugin and by the [sigma.renderers.edgeLabels](https://github.com/Linkurious/linkurious.js/tree/develop/plugins/sigma.renderers.edgeLabels) plugin.

#### Node text alignment

The default text alignment is on the right hand of nodes. Other positions are available using the `labelAlignment` setting:
* `left`
* `right`
* `top`
* `bottom`
* `center`
* `inside`: will center the label if it fits inside the node.

#### Text hover background

When hovering nodes, a white text background appears by default. You may set another color in RGB or RGBA using the `defaultHoverLabelBGColor` setting, or use the node color using `labelHoverBGColor = 'node'`.

### Nodes

#### Size

Set the `size` key of nodes to define a base value. The final node size is proportional to the max and min of the `size` values. If the Sigma setting `autoRescale` is `true` or is an array containing `'nodeSize'`, the node size is then linearly interpolated on screen on the range `[minNodeSize, maxNodeSize]` defined in Sigma settings. Finally, a power ratio relative to the zooming level is applied, as defined by the Sigma setting `nodesPowRatio` (no effect if `nodesPowRatio = 1`).

#### Border (stroke)

Node borders are defined on each node using the following keys: `border_size`, `border_color`. They can be defined for all nodes with the node border [settings](https://github.com/Linkurious/linkurious.js/blob/develop/plugins/sigma.renderers.linkurious/settings.js).

You may use an outer border using the [`sigma.renderers.linkurious`](https://github.com/Linkurious/linkurious.js/tree/develop/plugins/sigma.renderers.linkurious) plugin, for instance: ![External stroke](https://github.com/Linkurious/linkurious.js/wiki/media/node-external-stroke.png)

#### Levels

Node levels simulate layers of nodes using shadows to create depth. Shadows with different offset and blur are used to simulate depth. Inspired by [Google Material Design](https://www.google.com/design/spec/what-is-material/environment.html#environment-3d-world), 5 levels are available:

![nodelevels](https://github.com/Linkurious/linkurious.js/wiki/media/node-levels.png)

Node levels can be assigned on each node. They may be used to reinforce a highligh effect on hover or selected nodes.
#### Shapes

Set the `type` key of nodes to assign shapes. Sigma provides the `circle` shapes. More shapes are provided by the [`sigma.renderers.linkurious`](https://github.com/Linkurious/linkurious.js/tree/develop/plugins/sigma.renderers.linkurious) plugin.

![Circle](https://github.com/Linkurious/linkurious.js/wiki/media/node-circle.png)
![cross](https://github.com/Linkurious/linkurious.js/wiki/media/node-cross.png)
![equilateral](https://github.com/Linkurious/linkurious.js/wiki/media/node-equilateral.png)
![square](https://github.com/Linkurious/linkurious.js/wiki/media/node-square.png)
![diamond](https://github.com/Linkurious/linkurious.js/wiki/media/node-diamond.png)
![star](https://github.com/Linkurious/linkurious.js/wiki/media/node-star.png)

#### Colors

Set the `color` key of nodes with an hexadecimal, rgb or rgba string to set the color of a node.

#### Pie charts

The plugin [`sigma.renderers.linkurious`](https://github.com/Linkurious/linkurious.js/tree/develop/plugins/sigma.renderers.linkurious) can display node colors as pie charts.

![Pie charts](https://github.com/Linkurious/linkurious.js/wiki/media/node-pie-charts.png)

Set the `colors` key of nodes as an array of hexadecimal values. For instance:

```js
{
    id: 'n0',
    colors: ["#ECD078","#D95B43","#C02942","#542437","#53777A"]
}
```

See the [example file](https://github.com/Linkurious/linkurious.js/blob/develop/examples/renderers-linkurious-pie-charts.html) to display pie charts on nodes.

#### Font-icons

The plugin [`sigma.renderers.linkurious`](https://github.com/Linkurious/linkurious.js/tree/develop/plugins/sigma.renderers.linkurious) can display font-icons in nodes. [Font Awesome](http://fortawesome.github.io/Font-Awesome/) is particularly suited:

![icon1](https://github.com/Linkurious/linkurious.js/wiki/media/node-icon1.png)
![icon2](https://github.com/Linkurious/linkurious.js/wiki/media/node-icon2.png)
![icon3](https://github.com/Linkurious/linkurious.js/wiki/media/node-icon3.png)
![icon4](https://github.com/Linkurious/linkurious.js/wiki/media/node-icon4.png)

Adjust the **level of details** according to the size of nodes to display icons when zooming in.

#### Images

The plugin [`sigma.renderers.linkurious`](https://github.com/Linkurious/linkurious.js/tree/develop/plugins/sigma.renderers.linkurious) can display images in nodes.

![image1](https://github.com/Linkurious/linkurious.js/wiki/media/node-image1.png)
![image2](https://github.com/Linkurious/linkurious.js/wiki/media/node-image2.png)

Adjust the **level of details** according to the size of nodes to display images when zooming in.

### Edges

#### Size

Set the `size` key of edges to define a base value. The final edge size is proportional to the max and min of the `size` values. If the Sigma setting `autoRescale` is `true` or is an array containing `'edgeSize'`, the edge size is then linearly interpolated on screen on the range `[minEdgeSize, maxEdgeSize]` defined in Sigma settings. Finally, a power ratio relative to the zooming level is applied, as defined by the Sigma setting `edgesPowRatio` (no effect if `edgesPowRatio = 1`).

#### Shapes

Set the `type` key of edges to assign shapes. Sigma provides the following edge shapes: `line` (default), `arrow`, `curve`, `curvedArrow`:

![Lines](https://github.com/Linkurious/linkurious.js/wiki/media/lines.png)
![Arrows](https://github.com/Linkurious/linkurious.js/wiki/media/arrows.png)
![Curves](https://github.com/Linkurious/linkurious.js/wiki/media/curves.png)
![Curved Arrows](https://github.com/Linkurious/linkurious.js/wiki/media/curved-arrows.png)

Self-loops are supported:

![Self Loops](https://github.com/Linkurious/linkurious.js/wiki/media/self-loop.png)

More shapes are provided by the [`sigma.renderers.customEdgeShapes`](https://github.com/Linkurious/linkurious.js/tree/develop/plugins/sigma.renderers.customEdgeShapes) plugin: `dashed`, `dotted`, `parallel`, `tapered`:

![dashed](https://github.com/Linkurious/linkurious.js/wiki/media/dashed1.png)
![dotted](https://github.com/Linkurious/linkurious.js/wiki/media/dotted1.png)
![parallel](https://github.com/Linkurious/linkurious.js/wiki/media/parallel1.png)
![tapered](https://github.com/Linkurious/linkurious.js/wiki/media/tapered1.png)

#### Colors

Set the `color` key of edges with an hexadecimal, rgb or rgba string to set the color of an edge.