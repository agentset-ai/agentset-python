# ~~DocumentConfigOutputChunkingStrategy~~

[Deprecated] The legacy chunking strategy. This option is ignored by the current partition pipeline and kept only for backwards compatibility.

> :warning: **DEPRECATED**: We no longer support this option..

## Example Usage

```python
from agentset.models import DocumentConfigOutputChunkingStrategy

# Open enum: unrecognized values are captured as UnrecognizedStr
value: DocumentConfigOutputChunkingStrategy = "basic"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"basic"`
- `"by_title"`
