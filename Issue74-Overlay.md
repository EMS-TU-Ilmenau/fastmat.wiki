
### Example markdown templates

**HINT:** Most probably github will not render these JS-node powered plugin elements properly. We suggest to use some editor that can instead and clone the git repository to this wiki (and then edit and render it locally). One recommendation would be VS code using the "Markdown Preview Enhanced" plugin. Ah, yes. And the "overtype mode" plugin, since these "extensively minimalistic pile-of-plugin editors not even support overtype mode by default anymore... What times are these!


```ditaa (cmd=True)
+-------------------------------+
| +--------------+              |
| | cBLU         |              |
| |              |              |
| | Text         |              |
| +--------------+              |
|                               |
|                               | =====> output
|                               |
|                               |
|         blaaa                 |
|                               |
+-------------------------------+
```

```python
class A(object):
    def __getattr__(self, key):
        return "bla" + key

    def __getitem__(self, key):
        return "foo" + key

>>> inst = A()
>>> inst.blub
blablub
>>> inst['bar']
foobar
```

For further *mermaid* functionality, take a peek [here](https://mermaid-js.github.io/mermaid/)