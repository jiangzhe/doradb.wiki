## Background

Subquery is frequently used in SQL and introduces considerable complexity.

It can be executed directly as a sub-plan by replacing its correlated column with outer value.
The performance is bad because the execution is repeated for each outer row.

Most databases introduce some "unnesting" techniques to unnest the subquery, and convert it
to normal join(semi-join, anti-join, left-join, etc).

Here is an example:

```SQL
SELECT c0 FROM t0 WHERE EXISTS (SELECT 1 FROM t1 WHERE t0.c1 = t1.c1)
```

The unnested plan is simple:

![unnest-subquery-1](./img/unnest-subquery-1.png)

There are canonical rules for such "IN", "EXISTS" unnesting, but a little tricky for 
"NOT IN", "NOT EXISTS" due to null handling.
But that is not enough. 

We may have subqueries with join or union, with disjunctive conditions, 
with conditional evaluation, with nested subqueries.
Is there any global rule that can handle most cases?

## Formula

The primary formula is:

**T1 &#x29d1;(p) T2 = T1 &#x2a1d;(p&#x2227;T1=&#x1d6e2;(D))(D&#x29d1;T2))** where **D := &#x03a0;(&#x03dd;(T2)&#x2229;&#x1d6e2;(T1))(T1))**. 

See details of this formula in paper "[Unnesting Arbitrary Queries](http://www.btw-2015.de/res/proceedings/Hauptband/Wiss/Neumann-Unnesting_Arbitrary_Querie.pdf)". 

With this formula, we can unnest almost any subquery with following steps:

1. Convert subquery to dependent join, suppose outer table is R, inner query is S.
2. Build a duplicate-free table(D) from R, including keys in R and correlated columns in S.
3. Construct dependent join(T) for D and S.
4. Join R and T.

## Implementation

First, we need to define some intermediate operator to represent the subquery: Apply and MidSet.

```rust
pub enum Op {
    /// ...
    Apply {
        kind: ApplyKind,
        cor_cols: Vec<Expr>,
        inner_plan: QueryID,
    },
    MidSet {
        /// cols include correlated columns in
        cols: Vec<Expr>,
        ref_tbl: QueryID,
    }
}
```

todo

## Case Analysis

### Scalar subquery in projection

Here is an example:

```sql
SELECT (SELECT c0 FROM t1 WHERE t1.c1 = t2.c1)
FROM t2
```

![proj-scalar-subq](./img/proj-scalar-subq.png)

todo

## References

1) C. A. Galindo-Legaria, M. Joshi: Orthogonal Optimization of Subqueries and Aggregation.
2) M. Elhemali, C. A. Galindo-Legaria: Execution Strategies for SQL Subqueries.
3) T. Newmann, A. Kemper: Unnesting Arbitrary Queries.
