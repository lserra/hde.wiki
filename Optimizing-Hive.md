### Bucketing tables

The bucket concept is dividing Hive partition into number of equal clusters or buckets. 
Hive buckets distribute the data load into user defined set of clusters. Hive distribute on hash code of key mentioned in query. Bucketing is useful when it is difficult to create partition on a column as it would be having huge variety of data in that column on which we want to run queries.

```
CREATE TABLE <bucketed_table_name> (
    col1 INTEGER,
    col2 STRING,
    col3 STRING,
    col4 DATE, 
    ...
    )
PARTITIONED BY (col4 date)
CLUSTERED BY (col1) INTO 32 BUCKETS
STORED AS orc;
```

### Partitioning and/or Bucketing

- Choose partitioning fields that will not result in an excessive number of partitions. For example: 

`Year/Month/Day`​ -> is good practice.

`Timestamps`​ -> is not good practice.

Keep in mind the total amount of data expected so as not to end up with a large number of under-size files, which could result in:

- Losing the advantage of large streaming reads;
- Result in pointless load on the NameNode to track all the files.

Choose partitioning fields that:
- Appear in the where-clauses of the most important queries;
- Are the most restrictive on what data must be pulled in.

Favor wide partitioning over deep. One or two levels is usually plenty. Partitioning is pointless, even counter-productive, for “dimension” tables and other small tables:

- There is nothing to be gained by chopping them into smaller pieces, and more files to open;
- Such tables are used whole in other optimization strategies (e.g. broadcast joins), so chopping them up can actually hurt performance.

Partitioning is pointless if the partitioning fields do not restrict the data that needs to be read.
Bucketing and partitioning should be consistent with query types.

Bucketing works best for when queries either:
- Can be restricted by individual values such as customer ID;
- Require joins on a shared column that can be bucketed;
- Will be used for sampling.

Partitioning works best when:
- A field that is heavily used in where clauses will restrict the amount of data read;
- Data can be managed based on a particular field such as a date, e.g., we may want to archive older data.