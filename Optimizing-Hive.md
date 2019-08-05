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

Choose partitioning fields that will not result in an excessive number of partitions. For example: 

- `Year/Month/Day`​ -> is good practice

- `Timestamps`​ -> is not good practice

Keep in mind the total amount of data expected so as not to end up with a large number of under-size files, which could result in:

- Losing the advantage of large streaming reads;
- Result in pointless load on the NameNode to track all the files.

Choose partitioning fields that:
- Appear in the `where` clauses of the most important queries;
- Are the most restrictive on what data must be pulled in.

Favor wide partitioning over deep. One or two levels is usually plenty. Partitioning is pointless, even counter-productive, for “dimension” tables and other small tables:

- There is nothing to be gained by chopping them into smaller pieces, and more files to open;

Partitioning is pointless if the partitioning fields do not restrict the data that needs to be read.
Bucketing and partitioning should be consistent with query types.

Bucketing works best for when queries either:
- Can be restricted by individual values such as `customer ID`;
- Require joins on a shared column that can be bucketed;
- Will be used for sampling.

Partitioning works best when:
- A field that is heavily used in `where` clauses will restrict the amount of data read;
- Data can be managed based on a particular field such as a `date`, e.g., we may want to archive older data.

### Avoid loading too many small files

Hadoop works well with large files and it applies to Hive as well. We should avoid ingestion process that produces large number of small files. When producing outside Hive, use `Text` file format. Once we have data into Hive tables, then we can convert that to `ORC` or `Parquet` file format.

### Performance considerations for JOIN operations on Hive tables

Joins are important aspects of the SQL queries. Avoid using correlated queries and inline tables. Create temporary tables and try to use `inner join` wherever possible. We can also use the Hive `WITH` clause instead of temporary tables. Also we should avoid any queries that leads to CARTESIAN JOINS. Hive `WITH`​ clause example with the `SELECT​` statement:

```
WITH
   t1 as (SELECT 1),
   t2 as (SELECT 2),
   t3 as (SELECT 3)
   SELECT * from t1
   UNION ALL
   SELECT * from t2
   UNION ALL
   SELECT * from t3;
```

Hive ​ `WITH` clause in `INSERT` statements. We can use the `WITH` clause while inserting data to table. For example:

```
WITH
    t11 as (SELECT 10),
    t12 as (SELECT 20),
    t13 as (SELECT 3)
    INSERT INTO t1 
    SELECT * from t11
    UNION ALL
    SELECT * from t12
    UNION ALL
    SELECT * from t13;
```