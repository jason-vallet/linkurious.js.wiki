### Set new size

Size is a positive *number* stored as a key in node and edge objects, e.g. for a node:

```js
var n = sigmaInstance.graph.nodes('n1');
// n = { id:'n1', size:2 }
```

You can assign a new size by setting its value:

```js
n.size = 10;
```

### Apply sizes

The display won't be refreshed until you call the following method:

```js
sigmaInstance.refresh({ skipIndexation: true });
```

The `skipIndexation` parameter is optional but highly recommended. The `refresh` indeed triggers the spatial indexing of nodes and edges (depending on your settings), which is a slow operation. Because the position of nodes and edges has not changed, the current spatial index is still relevant.

### Sigma settings

Size of nodes and edges are relative to a minimum and a maximum values, defined in the following [[settings]]. These values determine the size of the smallest and the biggest node / edges on the screen when the camera ratio is 0. This mapping makes easier to display the graph, avoiding too big nodes that take half of the screen, or too small ones that are not readable. 

 * **minEdgeSize**
   * type: *number*
   * default value: `0.5`
 * **maxEdgeSize**
   * type: *number*
   * default value: `1`
 * **minNodeSize**
   * type: *number*
   * default value: `1`
 * **maxNodeSize**
   * type: *number*
   * default value: `8`

For instance, let the values assigned to node and edge sizes be between 0.1 and 1. By default, the smallest node will have a size of 1 (see settings above), and the biggest node a size of 8. We may increase the difference using different settings values as follows:

```js
var s = new sigma({
  graph: g,
  container: 'graph-container',
  settings: {
    minNodeSize: 0.5,
    maxNodeSize: 20
  }
});
```

Notice that if `minNodeSize == maxNodeSize` (respectively `minEdgeSize == maxEdgeSize`), then the minimal display size will be 0 and the maximal will be equal to the given value. And if they are both equal to 0, then there is no mapping, and the radius of the nodes will be their size.

### Mapping size to data property

The plugins [sigma.plugins.design](https://github.com/Linkurious/linkurious.js/tree/linkurious-version/plugins/sigma.plugins.design) helps you map the size of nodes and edges in function of a data property or a virtual property computed on the fly, such as the node degree (i.e. number of neighbors).