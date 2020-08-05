**DATE** data types do not exist in Hive. In Hive the dates are **STRING**. So, we should use the functions listed below to convert or to get results in the date format.

_UNIX_TIMESTAMP_() - returns the number of seconds from the [Unix epoch time](https://www.epochconverter.com/) (2020-08-05 00:00:00 UTC) using the default time zone. Also, the function converts the date in format `yyyy-MM-dd HH:mm:ss` into Unix timestamp. This will return the number of seconds between the specified date and the Unix epoch. If it fails, then it returns 0.

```sql
hive> select UNIX_TIMESTAMP('2020-08-05 00:00:00', 'yyyy-MM-dd');

OK
946665000
Time taken: 0.148 seconds, Fetched: 1 row(s)
```

_UNIX_TIMESTAMP_(`string date`, `string pattern`) - converts the date to the specified date format and returns the number of seconds between the specified date and Unix epoch. If it fails, then it returns 0.

```sql
hive> select FROM_UNIXTIME(UNIX_TIMESTAMP());

OK
2020-08-05 00:00:00
Time taken: 0.143 seconds, Fetched: 1 row(s)
```

_FROM_UNIXTIME_(`bigint number_of_seconds`  [, string format]) - converts the specified number of seconds from Unix epoch and returns the date in the format `yyyy-MM-dd HH:mm:ss`.

```sql
hive> select FROM_UNIXTIME(UNIX_TIMESTAMP());

OK
2020-08-05 00:00:00
Time taken: 0.153 seconds, Fetched: 1 row(s)
```

_TO_DATE_(`string timestamp`) - returns the date part of the timestamp in the format `yyyy-MM-dd`.

```sql
hive> select TO_DATE('2020-08-05 00:00:00');

OK
2020-08-05
Time taken: 0.17 seconds, Fetched: 1 row(s)
```

_YEAR_(`string date`) - returns the year part of the date.

```sql
hive> select YEAR('2020-08-05 00:00:00');

OK
2020
Time taken: 0.144 seconds, Fetched: 1 row(s)
```

_MONTH_(`string date`) - returns the month part of the date.

```sql
hive> select MONTH('2020-08-05 00:00:00');

OK
08
Time taken: 0.144 seconds, Fetched: 1 row(s)
```

_DAY_(`string date`), _DAYOFMONTH_(`date`) - The DAY or DAYOFMONTH function returns the day part of the date.

```sql
hive> select DAY('2020-08-05 00:00:00');

OK
5
Time taken: 0.178 seconds, Fetched: 1 row(s)
```

_HOUR_(`string date`) - returns the hour part of the date.

```sql
hive> select HOUR('2020-08-05 10:20:30');

OK
10
Time taken: 0.144 seconds, Fetched: 1 row(s)
```

_MINUTE_(`string date`) - returns the minute part of the timestamp.

```sql
hive> select MINUTE('2020-08-05 10:20:30');

OK
20
Time taken: 0.144 seconds, Fetched: 1 row(s)
```

_SECOND_(`string date`) - returns the second part of the timestamp.

```sql
hive> select SECOND('2020-08-05 10:20:30');

OK
30
Time taken: 0.16 seconds, Fetched: 1 row(s)
```

_WEEKOFYEAR_(`string date`) - returns the week number of the date.

```sql
hive> select WEEKOFYEAR('2020-08-05 10:20:30');

OK
32
Time taken: 0.144 seconds, Fetched: 1 row(s)
```

_DATEDIFF_(`string date1`, `string date2`) - returns the number of days between the two given dates.

```sql
hive> select DATEDIFF('2020-08-01', '2020-08-05');

OK
4
Time taken: 0.156 seconds, Fetched: 1 row(s)
```

_DATE_ADD_(`string date`, `int days`) - adds the number of days to the specified date.

```sql
hive> select DATE_ADD('2020-08-01', 4);

OK
2020-08-05
Time taken: 0.15 seconds, Fetched: 1 row(s)
```

_DATE_SUB_(`string date`, `int days`) - subtracts the number of days to the specified date.

```sql
hive> select DATE_SUB('2020-08-05', 4);

OK
2020-08-01
Time taken: 0.15 seconds, Fetched: 1 row(s)
```

We can't forget of the main task of a Data Engineer when is working with ETL processes is to make **DATE CONVERSIONS**, and sometimes this can be a big challenge:

> Converting `MMddyyyy` to Unix time

```sql
select CAST(SUBSTRING(FROM_UNIXTIME(UNIX_TIMESTAMP(dt, 'MMddyyyy')), 1, 10) as date) from SAMPLE;
```

> Converting `yyyy-MM-dd` to UNIX_TIMESTAMP

```sql
select UNIX_TIMESTAMP('dt','yyyy-MM-dd') from SAMPLE; 
```