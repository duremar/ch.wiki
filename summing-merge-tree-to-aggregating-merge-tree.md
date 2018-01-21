пусть у нас есть таблица с движком summing merge tree 
```
CREATE TABLE default.su ( 
    k UInt64,  
    s UInt64,  
    c UInt64
) ENGINE = SummingMergeTree PARTITION BY tuple() ORDER BY k
```
где ключ `k`,  `s` - это сумма чего-то, а `c` - это count чего-то. 

мы хотим переложить ее содержимое в таблицу с движком aggregated merge tree
```
CREATE TABLE default.ag ( 
    k UInt64,  
    s AggregateFunction(sum, UInt64),  
    c AggregateFunction(count)
) ENGINE = AggregatingMergeTree PARTITION BY tuple() ORDER BY k 
```
для sum сравнительно просто проинициализировать состояние агрегатной функции любым числом, например `arrayReduce('sumState',[42])`, а вот с count все несколько сложнее, чтобы получить count с миллионом внутри надо скормить в аналогичное выражение массив длиной миллион, что в промышленных масштабах начинает выглядеть не очень. 

можно было бы применить битовую магию чтобы скрафтить состояние агрегатной функции из значения `su.c`, но есть сложность связанная с представлением внутреннего состояния: если, например, у функции sum внутреннее состояние это 8 байт суммы, то у count, чтобы занимать меньше места для маленьких каунтов, используется variable length encoding, (еще одна проблема на пути такого решения состоит в том что ни сделать `cast('0xcafebabe' as AggregateFunction(count))` , ни сделать insert в столбец типа `AggregateFunction(_)` чего-то более сложного чем строка-константа ClickHouse не разрешает). 

тем не менее, мы можем сделать функцию count -> state следующим образом:
во-первых, мы можем посчитать state для произвольных небольших count:  `select countState() from numbers(42)`
во-вторых, для больших агрументов мы можем посчитать state из уже известных с помощью `countMergeState`

дальше наивное решение состоит в том, что мы узнаем все существующие count в нашей summing merge tree таблице, делаем 
таблицу
```
CREATE TABLE count_state (
    count UInt64, 
    state AggregateFunction(count)
) ENGINE = Log;
```
заполняем ее, и потом делаем select state джойн sum(c) = count.
так мы делать не будем, т.к. фаза заполнения может занять произвольное время и может получиться достаточно длинная таблица. 

вместо этого мы воспользуемся наличием функции `bitmaskToArray`, которая раскладывает число в массив степеней двойки из которых это число состоит. целиком наша статегия будет состоять в следующем

1. заполняем таблицу count_state состоянием агрегатных функций для степеней двойки
```
insert into count_state select 0, cast([][1] as AggregateFunction(count)); -- или arrayReduce('countState', emptyArrayUInt8())
insert into count_state select 1,countState() from numbers(1);
insert into count_state select 2,countState() from numbers(2);
insert into count_state select 4,countState() from numbers(4);
insert into count_state select 8,countState() from numbers(8);
insert into count_state select 16,countState() from numbers(16);
insert into count_state select 32,countState() from numbers(32);
insert into count_state select 64,countState() from numbers(64);
insert into count_state select 128,countState() from numbers(128);
insert into count_state select 256,countState() from numbers(256);
insert into count_state select 512,countState() from numbers(512);
insert into count_state select 1024,countState() from numbers(1024);
insert into count_state select 2048,countState() from numbers(2048);
insert into count_state select 4096,countState() from numbers(4096);
insert into count_state select 8192,countState() from numbers(8192);
insert into count_state select 16384,countState() from numbers(16384);
insert into count_state select 32768,countState() from numbers(32768);
insert into count_state select 65536,countState() from numbers(65536);
insert into count_state select 131072,countState() from numbers(131072);
insert into count_state select 262144,countState() from numbers(262144);
insert into count_state select 524288,countState() from numbers(524288);
insert into count_state select 1048576,countState() from numbers(1048576);
insert into count_state select 2097152,countState() from numbers(2097152);
insert into count_state select 4194304,countState() from numbers(4194304);
insert into count_state select 8388608,countState() from numbers(8388608);
insert into count_state select 16777216,countState() from numbers(16777216);
insert into count_state select 33554432,countState() from numbers(33554432);
insert into count_state select 67108864,countState() from numbers(67108864);
insert into count_state select 134217728,countState() from numbers(134217728);
insert into count_state select 268435456,countState() from numbers(268435456);
insert into count_state select 536870912,countState() from numbers(536870912);
insert into count_state select 1073741824,countState() from numbers(1073741824);
insert into count_state select 2147483648,countState() from numbers(2147483648);
insert into count_state select 4294967296,countState() from numbers(4294967296);
```
на сервере, который использовался для экспериментов, запросы выше работали со скоростью 125M rows/s и суммарно заняли около одной минуты, дальше время будет расти экспоненциально, и если есть необходимость конвертировать в countState для бОльших значений, стоит использовать запрос вида 
```
SELECT sum(count), countMergeState(state) FROM (
    SELECT * FROM count_state WHERE count = N
    UNION ALL 
    SELECT * FROM count_state WHERE count = N
) 
```
2. агрегируем таблицу summing merge tree по ключу
3. раскладываем значение count по степеням двойки. при этом не забываем про ноль, иначе строка с count=0 при конвертации пропадет. для этого нужна специальная "степень двойки", которая равна нулю и которой соответствует начальное состояние агрегатной функции.
4. джойним на `count_state`
5. собираем состояние для вставки в aggregated merge tree

итого, запрос для таблиц, объявленных в начале страницы, выглядит следующим образом
```
insert into ag
SELECT k, any(ss) AS s, countMergeState(state) AS c
FROM (
    SELECT 
        k, 
        arrayReduce('sumState', [sum(s)]) AS ss, 
        arrayJoin(if(sum(c) > 0, bitmaskToArray(sum(c)), [0])) AS count
    FROM su 
    GROUP BY k
) 
ALL INNER JOIN count_state USING (count)
GROUP BY k
```

стоит отметить, что решение выше не обобщается "в лоб" на несколько count-столбцов, т.к. содержит arrayJoin, тем не менее конвертацию можно провести и в этом случае.

пусть даны таблицы 
```
drop table su2;
drop table ag2;

CREATE TABLE default.su2 ( 
    k UInt64,  
    s UInt64,  
    c UInt64,  
    c2 UInt64
) ENGINE = SummingMergeTree PARTITION BY tuple() ORDER BY k; 

CREATE TABLE default.ag2 ( 
    k UInt64,  
    s AggregateFunction(sum, UInt64),  
    c AggregateFunction(count),  
    c2 AggregateFunction(count)
) ENGINE = AggregatingMergeTree PARTITION BY tuple() ORDER BY k ;

insert into su2 select number,number,number,number from numbers(20000000);
```

тогда последовательная конвертация в `countState` возможна с помощью например вот такого запроса:
```
insert into ag2
SELECT k, arrayReduce('sumState', [any(s)]), any(c), countMergeState(state) AS c2
FROM (
    SELECT k, any(ss) AS s, 
        countMergeState(state) AS c, 
        arrayJoin(if(any(cc2) > 0, bitmaskToArray(any(cc2)), [0])) AS count2
    FROM (
        SELECT k, sum(s) AS ss, 
            arrayJoin(if(sum(c) > 0, bitmaskToArray(sum(c)), [0])) AS count, 
            sum(c2) AS cc2
        FROM su2 
        GROUP BY k ) 
    ALL INNER JOIN count_state USING (count)
    GROUP BY k
) ALL INNER JOIN (
    SELECT count AS count2, state FROM count_state 
) USING (count2)
GROUP BY k
```

если все прошло хорошо, то запрос
```
select count() from (
    select k,sumMerge(s) as ss, countMerge(c) as cc, countMerge(c2) as cc2 from ag2 group by k
) all full outer join (
    select k, sum(s) as ss, sum(c) as cc, sum(c2) as cc2 from su2 group by k
) using (k,ss,cc,cc2)
```
должен выдать то же количество строк, что и каждый из подзапросов.

можно проследить как растет время исполнения и количество использованной памяти с ростом количества ключей 
```
Elapsed: 4.711 sec. Processed 1.00 million rows, 32.07 MB (212.28 thousand rows/s., 6.81 MB/s.)
Elapsed: 27.001 sec. Processed 5.00 million rows, 160.07 MB (185.18 thousand rows/s., 5.93 MB/s.)
Elapsed: 58.601 sec. Processed 10.00 million rows, 320.07 MB (170.65 thousand rows/s., 5.46 MB/s.)

Code: 241. DB::Exception: Received from localhost:9000, ::1. DB::Exception: Memory limit (for query) exceeded: would use 14.63 GiB (attempt to allocate chunk of 1073741824 bytes), maximum: 13.97 GiB. 
0 rows in set. Elapsed: 57.169 sec. Processed 20.00 million rows, 640.07 MB (349.84 thousand rows/s., 11.20 MB/s.) 
```
между 10М и 20М строк запрос начинает падать по памяти, это значит что пришло время посмотреть видео: 

https://www.youtube.com/watch?v=F-o-a00R4fc