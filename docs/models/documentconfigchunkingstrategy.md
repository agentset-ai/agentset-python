# ~~DocumentConfigChunkingStrategy~~

[Deprecated] The legacy chunking strategy. This option is ignored by the current partition pipeline and kept only for backwards compatibility.

> :warning: **DEPRECATED**: We no longer support this option..

## Example Usage

```python
from agentset.models import DocumentConfigChunkingStrategy
value: DocumentConfigChunkingStrategy = "basic"
```


## Values

- `"basic"`
- `"by_title"`
