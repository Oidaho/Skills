# Exception examples

These examples show how exception handling can be combined with block separation,
named messages, and explicit causes. Exception types and messages should match
the actual contract of the code.

## Converting and validating a value

Only the conversion is inside `try`: it is the operation whose `ValueError` is
translated. Invalid negative values are rejected separately, with no underlying
exception as their cause.

```python
def parse_limit(value: str) -> int:
    try:
        limit = int(value)

    except ValueError as error:
        msg = f"Invalid limit: {value}"
        raise ValueError(msg) from error

    if limit < 0:
        msg = "Limit must be non-negative"
        raise ValueError(msg) from None

    return limit
```
