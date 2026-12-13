# Blank lines and visual layout

Separate language constructs and unrelated instructions with blank lines at every
nesting level. Separate adjacent conditional and loop blocks, a completed block
from the next action, and `return` or other control transfers from separate
surrounding actions. Do not put a blank line between a construct's header and its
body.

Separate clauses of the same construct too: put a blank line before `elif`,
`else`, `except`, and `finally`. Apply the same separation to nested constructs,
including `with` blocks.

```python
for user in users:
    if not user.is_active:
        continue

    names.append(user.name)

return names
```

Group related assignments together. Separate class attributes by visibility and
instance attributes in `__init__` by visibility and meaning. See
[organization](organization.md) for class ordering.

Aim for a compact, roughly rectangular appearance without protruding long lines
or excessive wrapping. This is a visual goal, not a requirement for lines to have
equal lengths. Reword or shorten messages, log text, and identifiers when this
keeps an expression on one line, while preserving meaning, clarity, and
compatibility. Do not invent word abbreviations to achieve this.

[Example: block separation in a loop](../examples/flow.md#collection-with-additional-actions)

[Example: attribute groups](../examples/organization.md#class-attributes-properties-and-visibility-groups)
