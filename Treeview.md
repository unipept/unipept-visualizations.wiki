The Treeview is a visualization for hierarchical quantitative data that renders a tree that visually shows the parent-child relationships between all the different nodes. The size of each node can be independently set in order to showcase quantitative information about each node's underlying value.

![Treeview showcase](https://raw.githubusercontent.com/unipept/unipept-visualizations/main/examples/treeview-taxonomy.png)

A [live example](https://observablehq.com/@unipept/treeview-example) of this visualization can be found on Observable.

# Internals
The treeview visualization internally works with an SVG. This solution proves to be fast enough for almost any kind of input. The SVG can directly be downloaded or converted to a PNG using an external library (such as [Canvg](https://github.com/canvg/canvg)).

# API
## Treeview
### `constructor`
The constructor of the `Treeview` class automatically starts rendering the treeview upon invocation and has the following signature:

* `element: HTMLElement`: The `HTMLElement` in which the treeview should be rendered.
* `data: DataNodeLike`: The root node of the hierarchical data that should be rendered by this treeview. See [`DataNode`](https://github.com/unipept/unipept-visualizations/wiki/DataNode) for how to construct these objects properly.
* `options: TreeviewSettings` (*optional*): Can be used to configure the treeview before rendering. See below for all the options that are currently supported.

### `reset`
Rerender the visualization from the root of the tree, undoing any nodes the user expanded or collapsed.

## TreeviewNode
A subclass of the `DataNode` class that has a few extra utility methods. A `TreeviewNode` can be collapsed or expanded (together with all of its children). The following methods are supported and are not available on regular `DataNode` objects:

### `isCollapsed: boolean`
Returns true if the current node is in the collapsed state (which means that its children should not be rendered at this moment).

### `setCollapsed: void`
Function that accepts one parameter which is used to change the collapsed state of this node.
* `value: boolean`: Pass true to collapse this node, pass false otherwise.

### `isSelected: boolean`
Returns true if the current node is selected.

### `setSelected: void`
Mark this node and all of its children as (de)selected.
* `value: boolean`: Pass true to mark this node (and all children) as selected. Pass false otherwise.

### `collapseAll: void`
Recursively collapse all children of this node.

### `collapse: void`
Collapse this node (and none of its children).

### `expandAll: void`
Expand this node and all of its children recursively.

### `expand: void`
Expand this node and all children that are at maximum `i` levels deeper than the current node.
* `i: number`: Maximum amount of levels deeper at which nodes will be expanded.

### `setColor: void`
Recursively set the color of this node and all of its children.
* `color: string`: Color that should be associated with this node and all children.

## TreeviewSettings
A `TreeviewSettings` object can be used to fully configure the treeview and specifies a variety of different properties:

### Values
* `width: number` (*optional*, default = 800): Maximum width of the visualization in pixels.
* `height: number` (*optional*, default = 800): Maximum height of the visualization in pixels.
* `enableTooltips: boolean` (*optional*, default = true): Are tooltips shown when hovering over a node in the treeview?
* `tooltipContainer: HTMLElement | string | null` (*optional*, default = null): Element the tooltip is appended to, or a selector for it. The default is the body of the document that holds the visualization, and visualizations that share a container also share a single tooltip element. Browsers that support the popover API show the tooltip in the top layer, which is painted above a fullscreen element, so this only needs to be set for fullscreen support in browsers that do not: point it at the element that is made fullscreen and the tooltip goes fullscreen along with it.
* `colorProviderLevels: number` (*optional*, default = 1): How many levels deep the `colorProvider` function is called, and thus up until which depth nodes are explicitly coloured. By default only the direct children of the root node are distinctly coloured.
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
* `linkStrokeColor` (*optional*, default = generic link stroke color function): Function that returns a color to use as link color between two nodes. This function needs to return a valid HTML color string and receives 1 parameter:
    * `l: d3.HierarchyPointLink<TreeviewNode>`: Link containing a source and target node for which the link stroke color should be determined.
* `colorProvider` (*optional*, default = generic color function): Function that returns the color that should be used for a specific node. This actually corresponds to the specific color scale that should be used for this visualization. This function needs to return a valid HTML color string and receives 1 parameter:
    * `d: TreeviewNode`: current node for which the color should be determined.
* `getLabel` (*optional*, default = function that returns the name of a node): Function that returns a string that should be used as a label for a node.
    * `d: TreeviewNode`: Node for which the label should be returned.
* `getTooltip` (*optional*, default = generic tooltip function) Returns the html to use as tooltip for a node. Is called
with a node that represents the current node that's being hovered by the user. The result of getTooltipTitle is used for the header and getTooltipText is used for the body of the tooltip by default. This function needs to return a string representing HTML-code that will be executed and receives 1 parameter:
    * `d: TreeviewNode`: Node for which the tooltip should be returned.
**NOTE: Be very cautious in passing user input directly as a result of this function. Please always sanitize the user's
input before returning it, as this might lead to reflected XSS-attacks.**
* `getTooltipTitle` (*optional*, default = generic title function) Returns text that's being used for the title of a tooltip. This tooltip provides information to the user about the node that's currently hovered by the mouse cursor. This function needs to return a string representing HTML-code that will be executed and receives 1 parameter:
    * `d: TreeviewNode`: Node for which the title should be returned.
**NOTE: Be very cautious in passing user input directly as a result of this function. Please always sanitize the user's
input before returning it, as this might lead to reflected XSS-attacks.**
* `getTooltipText` (*optional*, default = generic body function) Returns text that's being used for the body of a tooltip. This tooltip provides information to the user about the node that's currently hovered by the mouse cursor. This function needs to return a string representing HTML-code that will be executed and receives 1 parameter:
    * `d: TreeviewNode`: Node for which the tooltip body text should be returned.
**NOTE: Be very cautious in passing user input directly as a result of this function. Please always sanitize the user's
input before returning it, as this might lead to reflected XSS-attacks.**