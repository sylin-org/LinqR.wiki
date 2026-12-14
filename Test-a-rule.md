# Could anyone qualify under the new rule alone?

[Home](https://github.com/sylin-org/LinqR/wiki/Home) · [Run the example](https://github.com/sylin-org/LinqR/wiki/Run-the-example) · **Check a rule** · [Build a queue](https://github.com/sylin-org/LinqR/wiki/Build-a-queue) · [Follow the count](https://github.com/sylin-org/LinqR/wiki/Follow-a-count) · [Inspect a query](https://github.com/sylin-org/LinqR/wiki/Inspect-a-query)

Suppose the queue is empty. Running `proposed.except(&current)` over it
finds nobody. Would that still be true tomorrow?

For supported expressions, LinqR can construct a ticket that distinguishes
two rules. You can do this before connecting a database or writing a fixture.

## Ask for a counterexample

In the [ticket project](https://github.com/sylin-org/LinqR/wiki/Run-the-example), add `features = ["verify"]` inside
the braces of the `linqr` dependency, after the revision and a comma.
Insert this block just after the definitions of `current` and `proposed`.

```rust
let change = current.compare(&proposed);
if let Some(t) = change.added.materialize()? {
    assert!(!current.matches(&t)? && proposed.matches(&t)?);
    println!("An assigned, open ticket worth {} points qualifies.", t.points);
}
```

Run `cargo run`. On the example revision, LinqR found an **open, assigned
ticket worth 8 points**. The assertion tests the generated ticket against
both original filters. Any ticket passing that assertion establishes that
the two rules can disagree.

## What if there is no example?

Check `change.added` before drawing a conclusion.

| Result | What you know |
| --- | --- |
| `Satisfiable` | A possible ticket qualifies under the proposal alone. |
| `Unsatisfiable` | No ticket in the modeled domain can qualify under the proposal alone. |
| `Unknown` | The verifier couldn't decide. |

The last two cases can both yield `None` from `materialize`. Check
`change.removed` for the other direction.

Use `compare` to reason about possible rows. Run [the difference](https://github.com/sylin-org/LinqR/wiki/Home#ask-what-changed)
on your own tickets to find the actual impact.

**Next:** [Build a queue](https://github.com/sylin-org/LinqR/wiki/Build-a-queue) · Reference: [Verification semantics](https://github.com/sylin-org/LinqR/blob/feaf8582d76a6eaf255c4fea19c1d9ad5e97d173/docs/QUERY.md#bind-and-compare-filters)
