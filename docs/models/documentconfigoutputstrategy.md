# ~~DocumentConfigOutputStrategy~~

[Deprecated] Legacy processing strategy used by the previous partition API. This option is ignored by the current pipeline and kept only for backwards compatibility.

> :warning: **DEPRECATED**: We no longer support this option. Use `mode` instead..

## Example Usage

```python
from agentset.models import DocumentConfigOutputStrategy

# Open enum: unrecognized values are captured as UnrecognizedStr
value: DocumentConfigOutputStrategy = "auto"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"auto"`
- `"fast"`
- `"hi_res"`
- `"ocr_only"`
