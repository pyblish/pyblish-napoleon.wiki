#![](http://i.telegraph.co.uk/multimedia/archive/01398/NapoleonBonaparte_1398871c.jpg)
![](http://c300221.r21.cf1.rackcdn.com/napoleon-bonaparte-horoscope-1344067698_b.jpg)

## Napoleon

An asset framework, for Pyblish.

Napoleon defines a number of IDs and families that work together to shape your assets and organise your files. By using Napoleon, you align your studio with other technology that supports Napoleon, such as the [Pyblish Event][event] frontend and [Vyrsion][vyrsion]

[event]: https://github.com/pyblish/pyblish-event
[vyrsion]: https://github.com/vyrsion

### Indentifiers

An identifier is a unique property of an item within your working scene that distinguishes the item from others so as to allow users to define which items are to be published.

Available IDs in Napoleon:

- `pyblish.napoleon.instance`
- `pyblish.napoleon.group`

#### `pyblish.napoleon.instance`

This ID indicates that this node is an instance and should get picked up during selection of Napoleon instances.

#### `pyblish.napoleon.group`

Nodes with this attribute are treated as containers of additional instances, instances which aren't necessarily published upon publishing the group itself.

Examples include publishing a rig with point-cache and animation instances. 

### Family

Families associate instances with plug-ins.

Available families in Napoleon:

- `napoleon.model`
- `napoleon.rig`
- `napoleon.animation`

#### `napoleon.model`

A model represents a geometric surface, typically a character or prop.

Models have the following sub-families:

- `napoleon.model.character`
- `napoleon.model.prop`
- `napoleon.model.vehicle`

Each model are exported as Maya Binary and Obj, but also supports export via Maya Ascii and Alembic file formats. To toggle any of them on or off, add any of the following attributes to your instance:

```yaml
extractMb: true (default)
extractMa: false
extractObj: true (default)
extractAlembic: false
```

#### `napoleon.rig`

A rig represents an encapsulation of content with an associated interface for use by other artists. `napoleon.rig` has the following sub-families:

- `napoleon.rig.animation`
- `napoleon.rig.cloth`
- `napoleon.rig.light`
- `napoleon.rig.camera`

#### `napoleon.animation`

Animation represents the output of artists working on shots and has the following sub-families:

- `napoleon.animation.curves`
- `napoleon.animation.pointcache`

`curves` are exported as ATOM whereas `pointcache` is in Alembic.

### Features

- Alembic point-cache export
- ATOM animation export
- Asset export
- Per asset overrides
  Along with customisable defaults, options can also be overridden on a per-asset basis; such as choosing whether or not to include SDKs upon exporting an ATOM animation file for which name the resulting instance should receive once published.
