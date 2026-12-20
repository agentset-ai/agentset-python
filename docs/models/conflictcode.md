# ConflictCode

A short code indicating the error code returned.

## Example Usage

```python
from agentset.models import ConflictCode

# Open enum: unrecognized values are captured as UnrecognizedStr
value: ConflictCode = "conflict"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"conflict"`
- `"invite_pending"`
