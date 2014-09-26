An identifier is a unique property of an item within your working scene that distinguishes the item from others so as to allow users to define which items are to be published.

Available IDs in Napoleon:

- `pyblish.napoleon.instance`
- `pyblish.napoleon.group`

#### `pyblish.napoleon.instance`

This ID indicates that this node is an instance and should get picked up during selection of Napoleon instances.

#### `pyblish.napoleon.group`

Nodes with this attribute are treated as containers of additional instances, instances which aren't necessarily published upon publishing the group itself.

Examples include publishing a rig with point-cache and animation instances. 