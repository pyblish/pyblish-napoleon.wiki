> Napoleon currently only supports Autodesk Maya version 2008 and upwards.

To install Napoleon, expose the Python library to your Maya, such as via your PYTHONPATH. Next, add the following to your `userSetup.py`.

```python
import napoleon
napoleon.register_plugins()
```

Having done this, Pyblish will now have access to the Napoleon plug-ins and will publish instances corresponding to any of the provided families.

### [[Next: Families >>>|families]]