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

_FROM_UNIXTIME_(`bigint number_of_seconds`  [, string format]) - converts the specified number of seconds from Unix epoch and returns the date in the format 'yyyy-MM-dd HH:mm:ss'.

```sql
hive> select FROM_UNIXTIME(UNIX_TIMESTAMP());

OK
2020-08-05 00:00:00
Time taken: 0.153 seconds, Fetched: 1 row(s)
```

_TO_DATE_(```string timestamp```) - returns the date part of the timestamp in the format 'yyyy-MM-dd'.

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

MONTH(`string date`) - returns the month part of the date.

```sql
hive> select MONTH('2020-08-05 00:00:00');

OK
08
Time taken: 0.144 seconds, Fetched: 1 row(s)
```

DAY(`string date`), DAYOFMONTH(`date`) - The DAY or DAYOFMONTH function returns the day part of the date.

```sql
hive> select DAY('2020-08-05 00:00:00');

OK
5
Time taken: 0.178 seconds, Fetched: 1 row(s)
```