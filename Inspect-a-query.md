# Where did the work happen?

[Home](https://github.com/sylin-org/LinqR/wiki/Home) · [Run the example](https://github.com/sylin-org/LinqR/wiki/Run-the-example) · [Check a rule](https://github.com/sylin-org/LinqR/wiki/Test-a-rule) · [Build a queue](https://github.com/sylin-org/LinqR/wiki/Build-a-queue) · [Follow the count](https://github.com/sylin-org/LinqR/wiki/Follow-a-count) · **Inspect a query**

A count of two tells you nothing about how many rows crossed the database
boundary. Inspect the exact question you plan to run.

## Ask SQLite for its plan

In [the three-source program](https://github.com/sylin-org/LinqR/wiki/Follow-a-count), insert this line after
`db.insert(&tickets)?;` and before running the stored count.

```rust
println!("{}", table.ask(&reviews).explain()?);
```

Look for the count and the selected source. The report describes the request
and the engine's plan. SQLite computes the aggregate. A scan of the table
inside SQLite is consistent with delivering just one answer to Rust.

The layout and access path can vary with the database and indexes. For actual
delivery times, [attach a monitor to the execution](https://github.com/sylin-org/LinqR/blob/feaf8582d76a6eaf255c4fea19c1d9ad5e97d173/docs/PROVIDERS.md#inspect-a-run).
A plan alone can't tell you how long a run took.

## What happens when evaluation fails?

Return to [the original vector program](https://github.com/sylin-org/LinqR/wiki/Run-the-example). Add this example
before `Ok(())`. Ticket 45 has no estimate yet. A fixed budget divided by
that estimate would be undefined.

```rust
let mut queue = backlog();
queue.push(Ticket { id: 45, open: true, assignee: None, points: 0 });

let shares = queue.select(|t| 120 / t.points).count().run();
assert_eq!(shares, Err(EvalError::DivisionByZero));
```

Even a count observes an error in the projection it consumes. If the team
only wants estimates above zero, express that decision before dividing.

```rust
let estimated = queue.query(|t| t.points > 0)
    .select(|t| 120 / t.points).count().run()?;
assert_eq!(estimated, 4);
```

That rule belongs to the caller. LinqR has no basis for deciding whether a
zero estimate means free work, missing information or a mistake.

A provider that cannot preserve an operation must return an error.
[Check the four kinds of storage error](https://github.com/sylin-org/LinqR/blob/feaf8582d76a6eaf255c4fea19c1d9ad5e97d173/docs/PROVIDERS.md#errors) and the
[provider matrix](https://github.com/sylin-org/LinqR/blob/feaf8582d76a6eaf255c4fea19c1d9ad5e97d173/docs/PROVIDERS.md#conformance-matrix) before moving a query.

**End of the tour.** Reference: [Read a compiler error](https://github.com/sylin-org/LinqR/blob/feaf8582d76a6eaf255c4fea19c1d9ad5e97d173/docs/DIAGNOSTICS.md) · [Worked examples](https://github.com/sylin-org/LinqR/blob/feaf8582d76a6eaf255c4fea19c1d9ad5e97d173/docs/SCENARIOS.md) · [Verify an adapter](https://github.com/sylin-org/LinqR/blob/feaf8582d76a6eaf255c4fea19c1d9ad5e97d173/docs/ADAPTERS.md#verify-before-claiming-support)
