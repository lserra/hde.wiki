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
CREATE EXTERNAL TABLE IF NOT EXISTS <database name>.<table name>
(
	field1 STRING,
	...
	fieldn STRING
)
PARTITIONED BY (<partitionfieldname> vartype)
ROW FORMAT DELIMITED FIELDS TERMINATED BY '<field separator>'
LINES TERMINATED BY '<line separator>'
TBLPROPERTIES("skip.header.line.count"="1");

LOAD DATA INPATH '<path to the source file>'
INTO TABLE <database name>.<partitioned table name> 
PARTITION (<partitionfieldname>=<partitionfieldvalue>);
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
SELECT
    field1, field2, ..., fieldN
FROM <database name>.<partitioned table name>
WHERE <partitionfieldname>=<partitionfieldvalue> AND ...;
```

### Store Hive data in ORC format
---------------------------------

You cannot directly load data from blob storage into Hive tables that are stored in the ORC format. Here are the steps that you need to take to load data from your path to Hive tables stored in ORC format.

**Step 1** - create an external table `STORED AS TEXTFILE` and load data from your path to the table.

```
CREATE EXTERNAL TABLE IF NOT EXISTS <database name>.<external textfile table name>
(
	field1 STRING,
	field2 INT,
	...
	fieldn DATE
)
ROW FORMAT DELIMITED FIELDS TERMINATED BY '<field separator>' 
LINES TERMINATED BY '<line separator>'
STORED AS <format file> LOCATION '<path to the source file>'
TBLPROPERTIES("skip.header.line.count"="1");

LOAD DATA INPATH '<path to the source file>'
INTO TABLE <database name>.<table name>;
```

**Step 2** - create an internal table with the same schema as the external table in step 1, with the same field delimiter, and store the Hive data in the ORC format.

```
CREATE TABLE IF NOT EXISTS <database name>.<orc table name> 
(
	field1 STRING,
	field2 INT,
	...
	fieldn DATE
) 
ROW FORMAT DELIMITED FIELDS TERMINATED BY '<field separator>'
STORED AS ORC;
```

**Step 3** - Select data from the external table in step 1 and insert into the ORC table

```
INSERT OVERWRITE TABLE <database name>.<orc table name>
SELECT * FROM <database name>.<external textfile table name>;
```

Please notice, if the `TEXTFILE table <database name>.<external textfile table name>` has partitions, in *Step 3*, the `SELECT * FROM <database name>.<external textfile table name>` command selects the partition variable as a field in the returned data set. 

Inserting it into the `<database name>.<ORC table name>` fails since `<database name>.<ORC table name>` does not have the partition variable as a field in the table schema. In this case, you need to specifically select the fields to be inserted to `<database name>.<ORC table name>` as follows:

```
INSERT OVERWRITE TABLE <database name>.<orc table name>
PARTITION (<partition variable>=<partition value>)
SELECT field1, field2, ..., fieldn
FROM <database name>.<external textfile table name>
WHERE <partition variable>=<partition value>;
```

**Step 4** - it is safe to drop the <external textfile table name> when using the following query after all data has been inserted into <database name>.<ORC table name>:

```
DROP TABLE IF EXISTS <database name>.<external textfile table name>;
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
|hive.exec.orc.block.padding.tolerance|0.05|Define the tolerance for block padding as a decimal fraction of stripe size (for example, the default value 0.05 is 5% of the stripe size). For the defaults of 64Mb ORC stripe and 256Mb HDFS blocks, a maximum of 3.2Mb will be reserved for padding within the 256Mb block with the default hive.exec.orc.block.padding.tolerance. In that case, if the available size within the block is more than 3.2Mb, a new smaller stripe will be inserted to fit within that space. This will make sure that no stripe written will cross block boundaries and cause remote reads within a node local task|
|hive.exec.orc.default.compress|ZLIB|Define the default compression codec for ORC file|
|hive.exec.orc.encoding.strategy|SPEED|Define the encoding strategy to use while writing data. Changing this will only affect the light weight encoding for integers. This flag will not change the compression level of higher level compression codec (like ZLIB). Possible options are SPEED and COMPRESSION|
|hive.orc.splits.include.file.footer|false|If turned on, splits generated by ORC will include metadata about the stripes in the file. This data is read remotely (from the client or HiveServer2 machine) and sent to all the tasks|
|hive.orc.cache.stripe.details.size|(10,000)|Cache size for keeping meta information about ORC splits cached in the client|
|hive.orc.cache.use.soft.references|false|By default, the cache that ORC input format uses to store the ORC file footer uses hard references for the cached object. Setting this to true can help avoid out-of-memory issues under memory pressure (in some cases) at the cost of slight unpredictability in overall query performance|
|hive.io.sarg.cache.max.weight.mb|10|The maximum weight allowed for the SearchArgument Cache, in megabytes. By default, the cache allows a max-weight of 10MB, after which entries will be evicted. Set to 0, to disable SearchArgument caching entirely|
|hive.orc.compute.splits.num.threads|10|How many threads ORC should use to create splits in parallel|
|hive.exec.orc.split.strategy|HYBRID|What strategy ORC should use to create splits for execution. The available options are "BI", "ETL" and "HYBRID". The HYBRID mode reads the footers for all files if there are fewer files than expected mapper count, switching over to generating 1 split per file if the average file sizes are smaller than the default HDFS blocksize. ETL strategy always reads the ORC footers before generating splits, while the BI strategy generates per-file splits fast without reading any data from HDFS|
|hive.exec.orc.skip.corrupt.data|false|If ORC reader encounters corrupt data, this value will be used to determine whether to skip the corrupt data or throw an exception. The default behavior is to throw an exception|
|hive.exec.orc.zerocopy|false|Use zerocopy reads with ORC (This requires Hadoop 2.3 or later)|
|hive.merge.orcfile.stripe.level|true|When `hive.merge.mapfiles`, `hive.merge.mapredfiles` or `hive.merge.tezfiles` is enabled while writing a table with ORC file format, enabling this configuration property will do stripe-level fast merge for small ORC files. Note that enabling this configuration property will not honor the padding tolerance configuration (`hive.exec.orc.block.padding.tolerance`)|
|hive.orc.row.index.stride.dictionary.check|true|If enabled dictionary check will happen after first-row index stride (default 10000 rows) else dictionary check will happen before writing the first stripe. In both cases, the decision to use a dictionary or not will be retained thereafter|
|hive.exec.orc.compression.strategy|SPEED|Define the compression strategy to use while writing data. This changes the compression level of higher-level compression codec (like ZLIB). Value can be SPEED or COMPRESSION|