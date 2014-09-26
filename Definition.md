This chapter describes how Napoleon works and how to work with it in your pipeline.

#### Content Definitions

```json
{
  "Asset": "Re-mixable, re-usable content",
  "Shot": "Combination of assets"
}
```

Napoleon defines two distinct types of content on disk; `Asset` and `Shot`.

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