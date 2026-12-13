# Expressions and control flow examples

These snippets illustrate related style choices. `User`, `Order`, and
`ReportRepository` represent types from the surrounding project.

## Guard and reusable condition

The guard handles the missing user before accessing attributes. Named checks make
the eligibility condition easier to read; its result is reused after the block.

```python
def grant_reward(user: User | None, *, minimum_orders: int) -> bool:
    if user is None:
        return False

    has_verified_email = user.email_verified_at is not None
    has_order_history = user.completed_orders >= minimum_orders
    is_account_active = user.is_active

    if is_eligible := has_verified_email and has_order_history and is_account_active:
        send_reward(user)

    return is_eligible
```

## Simple collection and value choice

The comprehension filters a collection with one clear condition. The conditional
expression selects a message without adding separate branches.

```python
def active_user_summary(users: list[User]) -> str:
    active_users = [user for user in users if user.is_active]
    count = len(active_users)

    summary = f"Active users: {count}" if count else "No active users"

    return summary
```

## Collection with additional actions

An ordinary loop keeps the report creation and storage explicit. Blank lines
separate the guard from the related operations and the loop from the return.

```python
def create_reports(orders: list[Order], *, repository: ReportRepository) -> list[int]:
    report_ids: list[int] = []

    for order in orders:
        if not order.is_complete:
            continue

        report = build_report(order)

        repository.save(report)
        report_ids.append(report.id)

    return report_ids
```
