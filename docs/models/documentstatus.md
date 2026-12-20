# DocumentStatus

The status of the document.

## Example Usage

```python
from agentset.models import DocumentStatus

# Open enum: unrecognized values are captured as UnrecognizedStr
value: DocumentStatus = "BACKLOG"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"BACKLOG"`
- `"QUEUED"`
- `"QUEUED_FOR_RESYNC"`
- `"QUEUED_FOR_DELETE"`
- `"PRE_PROCESSING"`
- `"PROCESSING"`
- `"DELETING"`
- `"CANCELLING"`
- `"COMPLETED"`
- `"FAILED"`
- `"CANCELLED"`
