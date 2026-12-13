# Expressions and control flow

## Expressions and conditions

Aim for one logical action per line. Avoid long, dense expressions: extract
meaningful intermediate values or simplify the expression before resorting to
line breaks. If it cannot reasonably be simplified, leave its wrapping to the
project formatter.

For a complex condition, name its meaningful components. Do not extract each
part of a short condition when it is already clear. Preserve short-circuit
evaluation: an extracted expression must not access an object before a prior
check has established that it is not `None`.

```python
has_verified_email = user.email_verified_at is not None
has_purchase_history = user.completed_orders >= minimum_orders
is_account_active = user.status == "active"

if has_verified_email and has_purchase_history and is_account_active:
    grant_reward(user)
```

Combine nested `if` statements when both conditions guard the same block. Preserve
the order of evaluation, other actions, and any alternative branches.

When a condition's value is reused, prefer assigning it in the condition with
`:=` to a separate preceding assignment, if the Python version permits it:

```python
if is_expired := now >= expires_at:
    notify_expiration()

record_status(is_expired)
```

[Example: guard and reusable condition](../examples/flow.md#guard-and-reusable-condition)

## Choosing branches

Prefer a conditional expression for a simple choice of value whose branches need
no additional actions. Use an ordinary conditional block when a branch needs
additional logic. Where possible, avoid `else` by assigning a default before
the conditional and replacing it when needed. This is valid only when evaluating
the default unconditionally preserves the intended behavior.

Prefer separate `if` statements when they correctly express the logic. Use
`elif` when necessary, such as when conditions overlap and only the first
matching branch should run. Reserve `match` for exceptional cases that need
structural pattern matching. Separate `if` statements are evaluated independently:
do not replace `elif` with `if` if it changes behavior.

Allow an early `return` only for a guard that stops execution when further work is
unnecessary or impossible. Otherwise, reconsider the function's responsibilities
or refactor the affected code rather than adding an early return.

## Collections and strings

Prefer a comprehension for a short, clear collection with simple conditions. Use
a `for` loop when the construction has complex conditions or requires additional
actions; consider extracting a function or method for complex construction.

Use f-strings for string interpolation. Logging conventions are outside this
skill's scope.

[Example: simple collection and value choice](../examples/flow.md#simple-collection-and-value-choice)

[Example: collection with additional actions](../examples/flow.md#collection-with-additional-actions)
