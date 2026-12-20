# Mode

Processing mode for the parser. `fast` favors speed, `accurate` (pro subscription only) favors quality and layout fidelity, and `balanced` offers a compromise between the two. Defaults to `balanced`.

## Example Usage

```python
from agentset.models import Mode

# Open enum: unrecognized values are captured as UnrecognizedStr
value: Mode = "fast"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"fast"`
- `"balanced"`
- `"accurate"`
