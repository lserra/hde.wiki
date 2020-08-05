**DATE** data types do not exist in Hive. In Hive the dates are **STRING**. So, we should use the functions listed below to convert or to get results in the date format.

_UNIX_TIMESTAMP()_ - This function returns the number of seconds from the [Unix epoch time](https://www.epochconverter.com/) (2020-08-05 00:00:00 UTC) using the default time zone.

_UNIX_TIMESTAMP()_ - This function converts the date in format 'yyyy-MM-dd HH:mm:ss' into Unix timestamp. This will return the number of seconds between the specified date and the Unix epoch. If it fails, then it returns 0.

```shell
hive> select UNIX_TIMESTAMP('2020-08-05 00:00:00', 'yyyy-MM-dd');

OK
946665000
Time taken: 0.148 seconds, Fetched: 1 row(s)
```

_UNIX_TIMESTAMP(string date, string pattern)_ - This function converts the date to the specified date format and returns the number of seconds between the specified date and Unix epoch. If it fails, then it returns 0.

```shell
hive> select FROM_UNIXTIME(UNIX_TIMESTAMP());

OK
2020-08-05 00:00:00
Time taken: 0.143 seconds, Fetched: 1 row(s)
```

_FROM_UNIXTIME_(bigint number_of_seconds  [, string format]) - The FROM_UNIX function converts the specified number of seconds from Unix epoch and returns the date in the format 'yyyy-MM-dd HH:mm:ss'.

```shell
hive> SELECT FROM_UNIXTIME(UNIX_TIMESTAMP());

OK
2020-06-23 17:27:39
Time taken: 0.153 seconds, Fetched: 1 row(s)
```


TO_DATE( string timestamp )

The TO_DATE function returns the date part of the timestamp in the format 'yyyy-MM-dd'.

Example: TO_DATE('2000-01-01 10:20:30') returns '2000-01-01'


YEAR( string date )

The YEAR function returns the year part of the date.

Example: YEAR('2000-01-01 10:20:30') returns 2000


MONTH( string date )

The MONTH function returns the month part of the date.

Example: YEAR('2000-03-01 10:20:30') returns 3


DAY( string date ), DAYOFMONTH( date )

The DAY or DAYOFMONTH function returns the day part of the date.

Example: DAY('2000-03-01 10:20:30') returns 1