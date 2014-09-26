![](http://c300221.r21.cf1.rackcdn.com/napoleon-bonaparte-horoscope-1344067698_b.jpg)

## Napoleon

An asset framework, for Pyblish.

Napoleon defines a number of families that work together to shape assets and organise files. Napoleon defines two distinct types of content on disk; `Asset` and `Shot`.

**Table of contents**

- [[Installation|installation]]
- [[Identifiers|identifiers]]
- [[Families|families]]
- [[Features|features]]

#### Content Definitions

```json
{
  "Asset": "Re-mixable, re-usable content",
  "Shot": "Combination of assets"
}
```

Content is identified on disk using [cQuery][], a decentralised, schema-less tagging utility for content. Directories are tagged as being either an `Asset` or a `Shot`. The directory is then recognised by Napoleon and host published instances.

#### Instance Definitions

```json
{
  "type": "objectSet",
  "id": "pyblish.napoleon.instance"
}
```

An instance is identifier by type and ID. In Maya, an Instance is of type "objectSet" and carries the ID `pyblish.napoleon.instance`. By tagging the `objectSet` with this ID, Napoleon will recognise it as a Napoleon-conformant instance to be further processed by Napoleon plug-ins.


[cQuery]: https://github.com/abstractfactory/cquery
[event]: https://github.com/pyblish/pyblish-event
[vyrsion]: https://github.com/vyrsion