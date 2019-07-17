Nodes and edges are objects stored in `sigma.classes.graph`. See the [[Graph API]] to add and drop them from the graph.

## Nodes

Node objects must contain the following keys:

- `id` (*string* or *integer*): the node identifier.
- `x` (*float*): the X coordinate of the node in the space.
- `y` (*float*): the Y coordinate of the node in the space.

They optionally contain the following keys:

- `size` (*float*): the size of the node in the space.
- `type` (*string*): the shape of the node, e.g. `circle`. See [[Styling]].
- `color` (*(r,g,b)* or *(r,g,b,a)*): the color of the node.
- `label` (*string*): the text displayed along the node.
- `fixed` (*boolean*): if true, the [[Layouts]] may not change the node coordinates.
- `hidden` (*boolean*): the visibility state of the node. The adjacent edges of hidden nodes are hidden automatically.
- `active` (*boolean*): the active state of the node. See [`sigma.plugins.activeState`](https://github.com/Linkurious/linkurious.js/tree/develop/plugins/sigma.plugins.activeState).

## Edges

Edge objects must contain the following keys:

- `id` (*string* or *integer*): the edge identifier.
- `source` (*string* or *integer*): the identifier of the source node.
- `target` (*string* or *integer*): the identifier of the target node.

They optionally contain the following keys:

- `size` (*float*): the thickness of the edge in the space.
- `type` (*string*): the shape of the edge, e.g. `line`. See [[Styling]].
- `color` (*(r,g,b)* or *(r,g,b,a)*): the color of the edge.
- `label` (*string*): the text displayed along the edge.
- `hidden` (*boolean*): the visibility state of the edge.
- `active` (*boolean*): the active state of the edge. See [`sigma.plugins.activeState`](https://github.com/Linkurious/linkurious.js/tree/develop/plugins/sigma.plugins.activeState).