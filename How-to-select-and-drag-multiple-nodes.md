

### Minimal code

```js
// Initialize sigma:
var sigmaInstance = new sigma({
  graph: g, // contains an array of nodes and an array of edges
  renderer: {
    container: document.getElementById('graph-container'),
    type: 'canvas' // required
  },
  settings: {
    borderSize: 2,
    outerBorderSize: 3, // stroke size of active nodes
    defaultNodeBorderColor: '#fff',
    defaultNodeOuterBorderColor: 'rgb(236, 81, 72)' // stroke color of active nodes
  }
});

// Initialize the activeState plugin:
var activeState = sigma.plugins.activeState(sigmaInstance);

// Initialize the dragNodes plugin:
sigma.plugins.dragNodes(sigmaInstance, sigmaInstance.renderers[0], activeState);

// Initialize the lasso plugin:
var lasso = new sigma.plugins.lasso(sigmaInstance, sigmaInstance.renderers[0], {
  'strokeStyle': 'black',
  'lineWidth': 2,
  'fillWhileDrawing': true,
  'fillStyle': 'rgba(41, 41, 41, 0.2)',
  'cursor': 'crosshair'
});

// Listen for selectedNodes event from the lasso instance:
lasso.bind('selectedNodes', function (event) {

  // set all edges as "inactive" to avoid mixing active nodes and edges:
  activeState.dropEdges();

  // nodes within the lasso area:
  var nodes = event.data;

  // set all nodes as "inactive" if no node is selected:
  if (!nodes.length) activeState.dropNodes();

  // add the selected nodes to the "active" nodes:
  activeState.addNodes(nodes.map(function(n) { return n.id; }));

  setTimeout(function() {
    // disable the lasso tool after a selection:
    lasso.deactivate();
    // refresh the display to see the active nodes:
    sigmaInstance.refresh({ skipIdexation: true });
  }, 0);
});

// Enable the lasso tool right now (may be triggered anywhere in the code):
lasso.activate();
```

### Complete example

This example demonstrate a combinaison of multiple plugins to enhance user selection.

[See the example here.](https://github.com/Linkurious/linkurious.js/blob/linkurious-version/examples/select-and-drag-nodes.html)

### Limitations

The dragNodes and lasso plugins require to be initialized on a Canvas renderer.