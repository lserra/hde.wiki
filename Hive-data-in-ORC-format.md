### Partitioned table and store Hive data in ORC format
-------------------------------------------------------
If the data is large, partitioning the table is beneficial for queries that only need to scan a few partitions of the table. For instance, it is reasonable to partition the log data of a web site by dates.

In addition to partitioning Hive tables, it is also beneficial to store the Hive data in the Optimized Row Columnar (ORC) format. The Optimized Row Columnar (ORC) file format provides a highly efficient way to store Hive data. It was designed to overcome limitations of the other Hive file formats. Using ORC files improves performance when Hive is reading, writing, and processing data.

The ORC file format has many advantages such as:

- a single file as the output of each task, which reduces the NameNode's load
- Hive type support including datetime, decimal, and the complex types (struct, list, map, and union)
- light-weight indexes stored within the file
    - skip row groups that don't pass predicate filtering
    - seek to a given row
- block-mode compression based on the data type
    - run-length encoding for integer columns
    - dictionary encoding for string columns
- concurrent reads of the same file using separate RecordReaders
- ability to split files without scanning for markers
- bound the amount of memory needed for reading or writing
- metadata stored using Protocol Buffers, which allows addition and removal of fields

### Partitioned table
---------------------
Here is the Hive query that creates a partitioned table and loads data into it:

```
create external table if not exists <database name>.<table name>
(
	field1 string,
	...
	fieldn string
)
partitioned by (<partitionfieldname> vartype)
row format delimited fields terminated by '<field separator>'
lines terminated by '<line separator>'
tblproperties("skip.header.line.count"="1");

load data inpath '<path to the source file>'
into table <database name>.<partitioned table name> 
partition (<partitionfieldname>=<partitionfieldvalue>);
```

All the parameters that can be placed in the `tblproperties`. They are:

| Key | Default values | Note |
| ------------- |:-------------:| -----|
|orc.bloom.filter.columns|""|comma separated list of column names for which bloom filter should be created|
|orc.bloom.filter.fpp|0.05|false positive probability for bloom filter (must >0.0 and <1.0)|
|orc.compress|ZLIB|high level compression (one of NONE, ZLIB, SNAPPY)|
|orc.compress.size|(262,144)|number of bytes in each compression chunk|
|orc.create.index|true|whether to create row indexes|
|orc.row.index.stride|(10,000)|number of rows between index entries (must be >= 1000)|
|orc.stripe.size|(67,108,864)|number of bytes in each stripe|

When querying partitioned tables, it is recommended to add the partition condition at the beginning of the where clause as this improves the efficacy of searching significantly.

```
select
    field1, field2, ..., fieldN
from <database name>.<partitioned table name>
where <partitionfieldname>=<partitionfieldvalue> and ...;
```

### Store Hive data in ORC format
---------------------------------
You cannot directly load data from blob storage into Hive tables that are stored in the ORC format. Here are the steps that you need to take to load data from your path to Hive tables stored in ORC format.

**Step 1** - create an external table `STORED AS TEXTFILE` and load data from your path to the table.

```
create external table if not exists <database name>.<external textfile table name>
(
	field1 string,
	field2 int,
	...
	fieldn date
)
row format delimited fields terminated by '<field separator>' 
lines terminated by '<line separator>' stored as textfile 
location '<path to the source file>'
tblproperties("skip.header.line.count"="1");

load data inpath '<path to the source file>'
into table <database name>.<table name>;
```

**Step 2** - create an internal table with the same schema as the external table in step 1, with the same field delimiter, and store the Hive data in the ORC format.

```
create table if not exists <database name>.<orc table name> 
(
	field1 string,
	field2 int,
	...
	fieldn date
) 
row format delimited fields terminated by '<field separator>'
stored as orc;
```

**Step 3** - Select data from the external table in step 1 and insert into the ORC table

```
insert overwrite table <database name>.<orc table name>
select * from <database name>.<external textfile table name>;
```

Please notice, if the `TEXTFILE table <database name>.<external textfile table name>` has partitions, in *Step 3*, the `SELECT * FROM <database name>.<external textfile table name>` command selects the partition variable as a field in the returned data set. 

Inserting it into the `<database name>.<ORC table name>` fails since `<database name>.<ORC table name>` does not have the partition variable as a field in the table schema. In this case, you need to specifically select the fields to be inserted to `<database name>.<ORC table name>` as follows:

```
insert overwrite table <database name>.<orc table name>
partition (<partition variable>=<partition value>)
select field1, field2, ..., fieldn
from <database name>.<external textfile table name>
where <partition variable>=<partition value>;
```

**Step 4** - it is safe to drop the <external textfile table name> when using the following query after all data has been inserted into <database name>.<ORC table name>:

```
drop table if exists <database name>.<external textfile table name>;
```

### ORC File Dump Utility
-------------------------
The ORC file dump utility analyzes ORC files.  To invoke it, use this command:

```
// Hive version 1.3.0 and later:
hive --orcfiledump [-j] [-p] [-d] [-t] [--rowindex <col_ids>] [--recover] [--skip-dump] 
    [--backup-path <new-path>] <location-of-orc-file-or-directory>
```

- [-d] in the command will cause it to dump the ORC file data rather than the metadata (_Hive 1.1.0 and later_).
- [--rowindex <col_ids>] with a comma separated list of column ids will cause it to print row indexes for the specified columns, where 0 is the top level struct containing all of the columns and 1 is the first column id (_Hive 1.1.0 and later_).
- [-t] in the command will print the timezone id of the writer.
- [-j] in the command will print the ORC file metadata in JSON format. To pretty print the JSON metadata, add [-p] to the command.
- [--recover] in the command will recover a corrupted ORC file generated by Hive streaming.
- [--skip-dump] along with [--recover] will perform recovery without dumping metadata.
- [--backup-path] with a new-path will let the recovery tool move corrupted files to the specified backup path (default: /tmp).
- `<location-of-orc-file>` is the URI of the ORC file.
- `<location-of-orc-file-or-directory>` is the URI of the ORC file or directory. From Hive 1.3.0 onward, this URI can be a directory containing ORC files.

### ORC Configuration Parameters
--------------------------------
| Key| Default values | Note |
| ------------- |:-------------:| -----|
|hive.exec.orc.memory.pool|0.5|Maximum fraction of heap that can be used by ORC file writers|
|hive.exec.orc.write.format|""|Define the version of the file to write|
|hive.exec.orc.base.delta.ratio|8|Define the ratio of base writer and delta writer in terms of STRIPE_SIZE and BUFFER_SIZE|
|hive.exec.orc.default.stripe.size|(268,435,456) or (67,108,864)|Define the default ORC stripe size, in bytes (256 x 1024 x 1024) in 0.13.0 or (64 x 1024 x 1024) in 0.14.0|
|hive.exec.orc.default.block.size|(268,435,456)|Define the default file system block size for ORC files (256 x 1024 x 1024)|
|hive.exec.orc.dictionary.key.size.threshold|0.8|If the number of keys in a dictionary is greater than this fraction of the total number of non-null rows, turn off dictionary encoding.  Use 1 to always use dictionary encoding|
|hive.exec.orc.default.row.index.stride|(10,000)|Define the default ORC index stride in number of rows|
|hive.exec.orc.default.buffer.size|(262,144)|Define the default ORC buffer size, in bytes (256 x 1024)|
|hive.exec.orc.default.block.padding|true|Define the default block padding. ORC files should have an option to pad stripes to the HDFS block boundaries|
