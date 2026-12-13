# Exceptions

Keep only operations whose exceptions are being handled inside the `try` block;
place unrelated logic outside it. Catch specific exception types. Catch broad
`Exception` only when the business or code requirements explicitly call for
handling any error. If a tool warns about such a justified broad catch, suppress
that warning specifically with the tool's comment syntax.

Do not silently suppress unexpected exceptions: let them propagate to signal the
failure. Whether an unhandled exception terminates a process or container depends
on the surrounding entry point and runtime.

Reraise the active exception using bare `raise`, never `raise error`. When raising
a new exception from a caught exception, specify its cause with `from error`.
When raising a new exception without an underlying cause, use `from None`.

```python
try:
    user = repository.load(user_id)

except RepositoryError as error:
    msg = "Failed to load user"
    raise UserLoadError(msg) from error
```

[Example: converting and validating a value](../examples/exceptions.md#converting-and-validating-a-value)
