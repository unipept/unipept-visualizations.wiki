The Treeview is a visualization for hierarchical quantitative data that renders a tree that visually shows the parent-child relationships between all the different nodes. The size of each node can be independently set in order to showcase quantitative information about each node's underlying value.

![Treeview showcase](https://raw.githubusercontent.com/unipept/unipept-visualizations/develop/examples/treeview-taxonomy.png)

A [live example of this visualization](https://observablehq.com/@pverscha/unipept-heatmap-v2-live-example) can be found on Observable.

# Internals
The treeview visualization internally works with an SVG. This solution proves to be fast enough for almost any kind of input. The SVG can directly be downloaded or converted to a PNG using an external library (such as [Canvg](https://github.com/canvg/canvg)).

# API
## Treeview
### `constructor`
The constructor of the `Treeview` class automatically starts rendering the treeview upon invocation and has the following signature:

* `element: HTMLElement`: The `HTMLElement` in which the treeview should be rendered.
* `data: DataNodeLike`: The root node of the hierarchical data that should be rendered by this treeview. See [`DataNode`](https://github.com/unipept/unipept-visualizations/wiki/DataNode) for how to construct these objects properly.
* `options: TreeviewSettings` (*optional*): Can be used to configure the treeview before rendering. See below for all the options that are currently supported.

## TreeviewSettings
A `TreeviewSettings` object can be used to fully configure the treeview and specifies a variety of different properties:

### Values
* `width: number` (*optional*, default = 800): Maximum width of the visualization in pixels.
* `height: number` (*optional*, default = 800): Maximum height of the visualization in pixels.
* `enableTooltips: boolean` (*optional*, default = true): Are tooltips shown when hovering over a node in the treeview?
* `minNodeSize: number` (*optional*, default = 2): The minimal size of a node in pixels.
* `maxNodeSize: number` (*optional*, default = 105): The maximum size of a node in pixels.
* `enableExpandOnClick: boolean` (*optional*, default = true): Should a subtree be expanded / collapsed when it's root has been clicked?
* `enableAutoExpand: boolean` (*optional*, default = false): Should a heuristic be used to expand the most important branches when loading the initial visualization. A value to tweak this heuristic can be specified with the `autoExpandValue` option.
* `autoExpandValue: number` (*optional*, default = 0.8): Set this value to a number between 0 and 1 to tweak the auto expand heuristic of this treeview. A higher value causes more expansion.
* `levelsToExpand: number` (*optional*, default = 2): The number of levels to expand after clicking on a node and when loading the initial visualization.
* `enableRightClick: boolean` (*optional*, default = true): Should the tree *reroot* when right clicking a node?
* `enableInnerArcs: boolean` (*optional*, default = true): Should inner arcs be shown?
* `enableLabels: boolean` (*optional*, default = true): Should labels (containing the node names) next to the nodes be shown?
* `nodeDistance: number` (*optional*, default = 180): The horizontal distance in pixels between nodes.
* `animationDuration: number` (*optional*, default = 500): Time the animation should last (in milliseconds).

### Functions
* `nodeFillColor` (*optional*, default = generic color function): Function that returns a color to use as fill color. Is called with a `TreeviewNode` as parameter. This function needs to return a valid HTML color string and receives 1 parameter:
    * `d: TreeviewNode`: current node for which the color should be determined.
* `nodeStrokeColor` (*optional*, default = generic stroke color function): Function that returns a color that should be used as the stroke color for a node. Is called with a `TreeviewNode` as paramter. This function needs to return a valid HTML color string and receives 1 parameter:
    * `d: TreeviewNode`: current node for which the stroke color should be determined.
