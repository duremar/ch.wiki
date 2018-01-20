### как выбрать последнее значение
`argMax(value,time)` 
### как найти максимальное значение (неагрегированное)
`greatest(a,b)`

`arrayReduce('max', values)`

### как сделать flatten массивам (агрегированный)
```SELECT groupArrayArray(x) FROM (    SELECT [number] AS x    FROM system.numbers     LIMIT 10 ) ```

``` 
┌─groupArrayArray(x)────┐
│ [0,1,2,3,4,5,6,7,8,9] │
└───────────────────────┘
```

### как сделать накопительный отчет

```
SELECT user, date2, sum(v), any(v2) FROM (
    SELECT date AS date1, user, sum(value) AS v
    FROM my_metrics GROUP BY user, date
) ALL INNER JOIN (
    SELECT date AS date2, user, sum(value) AS v2
    FROM my_metrics GROUP BY user, date
) USING (user)
WHERE date1 <= date2
GROUP BY user, date2
ORDER BY user ASC, date2 ASC
```

tbd

```
select user, date, runningAccumulate(v,user), finalizeAggregation(v) from (
    select date, user, sumState(value) as v
    from my_metrics group by user, date order by user, date)
```
