- INNER JOIN keyword selects records that have matching values in both tables.

```
SELECT p.number
FROM Employee e JOIN e.phones p
```
-  Outer Joins
An outer join between two entities produces a domain in which only one side of the relationship is
required to be complete

LEFT JOIN/LEFT OUTER JOIN keyword returns all records from the left table (table1), and the matched records from the right table (table2). The result is NULL from the right side, if there is no match.

```
SELECT e, d
FROM Employee e LEFT JOIN e.department d
```

- Fetch joins are intended to help application designers optimize their database access and prepare query
results. They allow queries to specify one or more relationships that should be navigated
and prefetched by the query engine so that they are not lazy loaded later at runtime.
