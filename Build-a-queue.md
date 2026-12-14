# Which two tickets come first?

[Home](https://github.com/sylin-org/LinqR/wiki/Home) · [Run the example](https://github.com/sylin-org/LinqR/wiki/Run-the-example) · [Check a rule](https://github.com/sylin-org/LinqR/wiki/Test-a-rule) · **Build a queue** · [Follow the count](https://github.com/sylin-org/LinqR/wiki/Follow-a-count) · [Inspect a query](https://github.com/sylin-org/LinqR/wiki/Inspect-a-query)

The team can review two tickets today. A teammate asks for the biggest
open tickets. You rank the backlog, take two and check that they're open.
You only get one ticket. Why?

Add these snippets in order before `Ok(())` in [the original program](https://github.com/sylin-org/LinqR/wiki/Run-the-example).

## Save an ordering

```rust
let ranked = Ticket::plan().order_by(|t| (t.points.desc(), t.id));
```

The plan puts the biggest estimates first and uses the ID to break ties.
It holds no tickets. You can apply it to any queue of this type.

## Predict the IDs

```rust
let open_in_top_two = tickets.apply(&ranked)
    .take(2).query(|t| t.open)
    .select(|t| t.id).run()?;

let top_two_open = tickets.apply(&ranked)
    .query(|t| t.open).take(2)
    .select(|t| t.id).run()?;

println!("{open_in_top_two:?} versus {top_two_open:?}");
```

| Operation | Take two, then filter | Filter, then take two |
| --- | --- | --- |
| Ranked IDs | 44, 43, 42, 41 | 44, 43, 42, 41 |
| First operation | 44, 43 | 43, 42, 41 |
| Second operation | **43** | **43, 42** |

Ticket 44 has the biggest estimate and is closed. It uses one of the two
places only in the first query. LinqR preserves the order you write, even
when a database has a faster way to answer a slightly different question.

## How much work is that?

```rust
let (jobs, points) = tickets.apply(&ranked)
    .query(|t| t.open).take(2)
    .summarize(|g| (g.count(), g.sum(|t| t.points)))
    .run()?;
println!("{jobs} tickets, {points} points");
```

You get **2 tickets, 21 points**. Ask for the summary directly when you only
need the numbers.

For a longer queue, [pull pages on demand](https://github.com/sylin-org/LinqR/blob/feaf8582d76a6eaf255c4fea19c1d9ad5e97d173/docs/SCENARIOS.md#8-pull-the-next-page-when-the-caller-asks).
For a breakdown by owner, [group the rows](https://github.com/sylin-org/LinqR/blob/feaf8582d76a6eaf255c4fea19c1d9ad5e97d173/docs/SCENARIOS.md#5-how-is-open-work-split-between-owners).

**Next:** [Follow the count](https://github.com/sylin-org/LinqR/wiki/Follow-a-count) · Reference: [Save a plan or a question](https://github.com/sylin-org/LinqR/blob/feaf8582d76a6eaf255c4fea19c1d9ad5e97d173/docs/QUERY.md#plans-filters-and-questions)
