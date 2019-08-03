It’s very normal to want to know, what are the best practices around designing tables on Hive? What are there any tips/tricks on improving Hive performance. I understand that there may not be any silver bullets but any pointers would be very helpful. So, below are some of best practices/tips/tricks for Apache Hive:

#### Choose appropriate storage format:
Hive uses the HDFS as its storage. Ultimately, all your Hive tables are stored as Hadoop HDFS files. We should choose appropriate storage format that boost the query performance and improves data retrieval speed. 
Avoid using TEXT format, Sequence file format or complex storage format such as JSON. Ideally, RCFile (Row Columnar File) or Parquet or ORC files are best suited. If we are building data warehouse on Hive, for better performance we can use Parquet file format.

```sql
CREATE TABLE IF NOT EXISTS test_table (
col1 int,
col2 string )
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ','
STORED AS PARQUET;
```

But I recommend strongly, to use the ORC files. Because, ORC files, together with their specialized Reader, and Writer, enable numerous Hive optimizations including among other things:

- Specialized forms of compression for individual column data types, and higher rates of compression;
- The ability to skip processing entire ranges of rows within a block if they are not relevant to a query;
- The ability to skip decompression of columns that are not relevant to a query projection;
- Reduction of load on the NameNode because of fewer, bigger files;
- Support for reading multiple streams simultaneously from the same file, i.e., enables more parallelism.

The ORC storage strategy is both column oriented and row oriented. An ORC format file consist of tabular data that is written in “stripes” of a convenient size to process in a single mapper (256 MB and 512 MB are common sizes). Stripes may or may not be processed by separate tasks, and a single ORC file can contain many stripes, each of which is independent.

Type metadata from the Hive DDL is propagated into the storage format, which allows ORC readers and writers to do custom serialization and marshalling for columns based on column data type. Because the columns are compressed separately, only the columns that are in the projection for a query need be decompressed, which can greatly reduce not only CPU cost for decompression, but the memory use in the mapper.

Within a stripe, data is divided horizontally into row-groups, typically of 10,000 rows (the number of rows is called the “stride.”) For each row-group, an index contains:

- Statistics and aggregations, including min, max, sum, and whether or not there are anynulls, for every column;
- The offset into the stripe where the stream for each column starts;
- The ORC Reader uses the information in the index to enable a family of optimizations called “​ push-down predicates ​ ”. This means that Hive passes the ​ where conditions for a query down to the ORC Reader, which can use the predicate to determine whether entire blocks of 10,000 rows are relevant to the query before bothering to unpack the relevant columns from the block.

For instance, if the value from the ​ where condition is not within the min/max range for a block, the entire block can be skipped. Similarly, an “is-null” condition in a ​ where clause can allow an entire block to be skipped if the Reader knows in advance that the column contains no nulls. Sums are another case where the benefits can be large. If the Reader can already tell that all rows in a block meet a ​ where condition, the sum for the block can be returned without ever decompressing any columns. The result is that only a tiny proportion of the data in a stripe—or even no data at all—may end up being decompressed, marshaled and returned to Hive.

Using ORC format or converting existing data to ORC format is simple. To use it just add STORED AS orc​ to the end of your create table statements like this:

```sql
CREATE TABLE mytable (
...
) STORED AS orc;
```

To convert existing data to ORC format create a table with the same schema as the source table plus ​ STORED AS orc​ , then you can use issue a query like:

```sql
INSERT INTO TABLE orc_table_name SELECT * FROM old_table;
```
