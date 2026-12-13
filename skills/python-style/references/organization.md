# Names and organization

## Names, values, and types

Name Boolean variables with a short description of the flag, such as `is_active`,
`has_access`, or `can_edit`. Do not abbreviate words arbitrarily: use
`user_count`, not `usr_cnt`. Common abbreviations such as `id` and `api` are
acceptable. A one-letter name is acceptable when the name itself carries no
important meaning and the role is obvious from context, such as `p` in
`[p for p in people if p.is_active]`.

Keep a literal inline when its meaning is obvious, such as zero in a balance
check. Extract a named constant when the meaning of a value needs explaining.
Place constants at the beginning of the module; use a separate file only when many
constants are needed throughout the package.

Annotate variables when necessary to clarify their type, not mechanically. For
example, `active_users: list[User] = []` identifies the elements of an empty list.

## Functions and calls

At module level, place public, primary functions before protected helper
functions. A nested function is acceptable in a factory or for a highly specific
utility local to its enclosing function.

Pass the main object of an operation positionally or by name. Pass additional
parameters by name, subject to the callable's signature. When the main object is
the only argument, both `block(user)` and `block(user=user)` are acceptable.
Often declare additional parameters as keyword-only with `*`; this is a
preference, not an unconditional requirement. Preserve compatibility when
changing existing signatures.

[Example: calls and keyword arguments](../examples/organization.md#class-attributes-properties-and-visibility-groups)

## Classes

Place class attributes before methods, ordered public, protected, then private.
Separate visibility groups with blank lines. In `__init__`, use the same order
for instance attributes and separate both visibility and meaningful groups:

```python
self.session = session
self.broker = broker

self.users_repository = users_repository
self.clans_repository = clans_repository
```

Place `__new__` first among methods when present, followed by `__init__` when
present. Keep other lifecycle methods such as `__init_subclass__` near `__init__`.
Arrange ordinary methods in this order:

1. Instance methods, including `@property`.
2. Class methods.
3. Static methods.

Within each group, order methods public, protected, then private. Place a
property's setter and deleter immediately after its getter. Put other special
methods, such as `__str__` and `__repr__`, after ordinary methods at the bottom
of the class.

[Example: class attributes and properties](../examples/organization.md#class-attributes-properties-and-visibility-groups)

[Example: method groups](../examples/organization.md#method-groups)
