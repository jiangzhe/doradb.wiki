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
After that we will discuss how to implement unnesting for majority of those cases.

### Non-correlated scalar subquery

```sql
SELECT (SELECT count(*) FROM t1)
FROM t2
```

![non-correlated-subq](./img/non-correlated-subq.png)

Non-correlated subquery can be represented as a value cross join on single row.

> ## value cross join
> Value cross join is a specialized cross join that requires right side
> is scalar value (single row, single column).
> Make it different from common corss join will enable optimizer to move
> or refer it for more flexibility of operator reordering. 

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
Suppose `t1` is a remote table, `t2` has very small NDV(Number of distinct values)
on `t2.c1`, then table D is preferred to be generated and sent to remote to
filter `t1`. 
The technique is usually called semi-join reduction.

After all, we simplify the plan as `final plan` if possible, and reserve the potential to convert it back to `join plan` in later optimization stage.

### Non-correlated table subquery

#### EXISTS/NOT EXISTS

Non-correlated `EXISTS` and `NOT EXISTS` are converted to semi-join or anti-join with
no join condition.

A limit operator could be added and pushed down to reduce data transfer.

```sql
SELECT c0 FROM t1
WHERE EXISTS (SELECT * FROM t2 WHERE c2 = 0)
```
![non-correlated-exists](./img/non-correlated-exists.png)

#### IN/NOT IN

Non-correlated `IN` can be converted to semi-join if returned `NULL` can be treated
as `false`, e.g. within `WHERE` clause. Otherwise, a left mark join, special version
of left semi join should be generated, e.g. in projection.


> ## left semi join
> left semi join is similar to semi join, but it will retain all rows from 
> left table, and append a match flag to each row.
> it's NULL free because all nulls involved in matching will be marked as false.
>
> ## left mark join
> left mark join is similar to left semi join, but it can append null to
> result set.

```sql
SELECT c0 IN (SELECT c0 from t2) FROM t1
```

![non-correlated-proj-in](./img/non-correlated-proj-in.png)

Special handling on `NULL` value and empty set is necessary, consider below cases:

1. `1 in ()` returns `false`. `()` is not valid SQL but we can get it by `(SELECT c0 FROM t1 WHERE false)`.
2. `null in ()` returns `false`.
3. `1 in (1,2)` returns `true`.
4. `1 in (2,3)` returns `false`.
5. `1 in (1, null)` returns `true`.
6. `1 in (2, null)` returns `null`.

The performance is still good because all special handling is lightweight and 
can be applied to all rows / all unmatched rows in batch mode.

#### Quantified comparison

todo

### Correlated table subquery

#### EXISTS/NOT EXISTS

It is trivial to convert `EXISTS`, `NOT EXISTS` to semi join, anti join, 
left semi join or left anti join.

#### IN/NOT IN

It's trivial to convert correlated `IN` to semi-join, in `WHERE` clause.

It's not trivial to convert correlated `NOT IN`, even in `WHERE` clause, because
1. Comparison between `NULL` and any value returns `NULL`.
2. `NOT IN` an empty list returns true, no matter what value is on left side, e.g `NULL`.
3. if a list contains `NULL`, even if the value on left side does not equal to any
non-null values in the list, the result is still `NULL`.

```sql
SELECT c0 FROM t1
WHERE c0 NOT IN (
    SELECT t2.c0 FROM t2
    WHERE t1.c1 = t2.c1
)
```

![correlated-not-in](./img/correlated-not-in.png)

Between `apply plan` and `split join plan(DAG)` there could be one `anti join plan`,
which I didn't draw here. 
Because the anti join plan is similar to apply plan, maybe has a little better performance. 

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
