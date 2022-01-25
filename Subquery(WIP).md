## Background

Subquery is frequently used in SQL and introduces considerable complexity.

It can be executed directly as a sub-plan by replacing its correlated column with outer value.
The performance is terrible because the execution is repeated for each outer row.

Most databases introduce some "unnesting" techniques to unnest the subquery, and convert it to normal join(semi-join, anti-join, left-join, etc).

Here is an example:

```SQL
SELECT c0 FROM t0 WHERE EXISTS (SELECT 1 FROM t1 WHERE t0.c1 = t1.c1)
```

The unnested plan is simple:

![unnest-subquery-1](./img/unnest-subquery-1.png)

There are canonical rules for such "IN", "EXISTS" unnesting, but a little tricky for 
"NOT IN" due to null handling and existence check on empty set.

But that is not enough. We may have subqueries with join or union, with disjunctive conditions, with conditional evaluation, with nested subqueries.
Is there any global rule that can handle most cases?

## Formula

The primary formula is:

**T1 &#x29d1;(p) T2 = T1 &#x2a1d;(p&#x2227;T1=&#x1d6e2;(D))(D&#x29d1;T2))** where **D := &#x03a0;(&#x03dd;(T2)&#x2229;&#x1d6e2;(T1))(T1))**. 

With this formula, we can unnest almost any subquery with following steps:

1. Convert subquery to dependent join, suppose outer table is `R`, inner query is `S`.
2. Build a duplicate-free table `D` from `R`, including keys in `R` and correlated columns in `S`.
3. Construct dependent join `T` for `D` and `S`.
4. Convert `T` to a normal join `T'`.
5. Join `R` and `T'`.

After above steps, we've converted the subquery to a 3-way join.

The better thing is, in many cases intermediate table can be eliminated for free
and leave us just one normal join, reducing the complexity from O(n*m) to O(n), 
assume we have hash implementation for the logical join.

Note: The "dependent join" is mentioned in original paper, and it has another well-known name: apply operator. In subsequent chapters, I will use "apply" to refer to it.

See details of the formula in paper "[Unnesting Arbitrary Queries](http://www.btw-2015.de/res/proceedings/Hauptband/Wiss/Neumann-Unnesting_Arbitrary_Querie.pdf)". 

## Case Analysis

Now let's classify and analyze subqueries first.
After than we can see how to implement unnesting for most of the cases.

### Non-correlated scalar subquery

```sql
SELECT (SELECT count(*) FROM t1)
FROM t2
```

![non-correlated-subq](./img/non-correlated-subq.png)

Non-correlated subquery in projection can be represented as a value cross join on single row.

> ### value cross join
> Cross single join is a specialized cross join that requires right side
> is scalar value (single row, single column).

It also applies to non-correlated scalar subquery in selection and join condition.

### Correlated scalar subquery

```sql
SELECT (SELECT c0 FROM t1 WHERE t1.c1 = t2.c1)
FROM t2
```

![proj-scalar-subq](./img/proj-scalar-subq.png)

The transformation from `apply plan` to `join plan` is non-trivial. 

The basic idea is to create a distinct value set of all correlated columns in middle. 

on right side, it eliminates redundent computations.
Assume we have three identical rows in `t1`, in apply plan, the right side will
be executed three times, which is a waste as `v0` is identical.

on left side, a simple N:1 join can be performed to retrive the results.
If the correlated column(or free variable) is nullable, we can derive `D` with
non-null values and perform left join later.

The transformation from `join plan` to `final plan` requires equality predicate
of the correlated column `t2.c1` to enable replacing `t2.c1` with calculation
on `t1.c1`.

| predicate | support | reason | 
|-----------|---------|--------|
| `t1.c1 = t2.c1`     | Y | trivial |
| `t1.c1 = t2.c1 + 1` | Y | convert to `t2.c1 = t1.c1 - 1` |
| `t1.c1 = t1.c2 + t2.c1` | Y | convert to `t2.c1 = t1.c1 - t1.c2` |
| `t1.c1 = substring(t1.c2, 1, 2)` | N | can not convert |

This optimization is very similar to reversion of semi-join reduction.
Suppose `t1` is a remote table, `t2` have very small NDV(Number of distinct values)
on `t2.c1`, then table D is preferred to be generated and sent to remote to
filter `t1`. 
The technique is usually called semi-join reduction.
After all, we simplify the plan as `final plan` if possible and reserve the potential to convert it back to `join plan` in later optimization stage.

### Non-correlated table subquery

#### EXISTS/NOT EXISTS

```sql
SELECT c0 FROM t1
WHERE EXISTS (SELECT * FROM t2 WHERE c2 = 0)
```
![non-correlated-exists](./img/non-correlated-exists.png)

Non-correlated EXISTS and NOT EXISTS are converted to semi-join or anti-join with
no join condition.

#### IN/NOT IN

todo

#### Quantified comparison

todo

### Correlated table subquery

#### EXISTS/NOT EXISTS

todo

#### IN/NOT IN

```sql

```

It's trivial to convert correlated IN to semi-join.

It's not trivial to convert correlated NOT IN.

![correlated-not-in](./img/correlated-not-in.png)


#### Quantified comparison

todo

### Disjunctive subquery

todo

#### Single-disjunctive

todo

#### Multi-disjunctive

todo

### Subquery of joins

todo

### Nested Subquery

todo

## Implementation

todo

## References

1) C. A. Galindo-Legaria, M. Joshi: Orthogonal Optimization of Subqueries and Aggregation.
2) M. Elhemali, C. A. Galindo-Legaria: Execution Strategies for SQL Subqueries.
3) T. Newmann, A. Kemper: Unnesting Arbitrary Queries.
