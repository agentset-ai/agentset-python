# ForbiddenCode

A short code indicating the error code returned.

## Example Usage

```python
from agentset.models import ForbiddenCode

# Open enum: unrecognized values are captured as UnrecognizedStr
value: ForbiddenCode = "forbidden"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"forbidden"`
- `"exceeded_limit"`
