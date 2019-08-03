### How-to submit Hive queries
------------------------------
- Submit Hive queries directly in Hadoop Command-Line

`$ hive -e "<hive query>";`

- Submit Hive queries in .hql files

`$ hive -f "<path to the .hql file>"`

- Suppress progress status screen print of Hive queries

`$ hive -S -f "<path to the .hql file>"` or `hive -S -e "<Hive queries>`

- Output Hive query results to a local file

`$ hive -e "<hive query>" > <local path in the head node>`

### How-to create Hive database and tables
------------------------------------------

```sql
CREATE DATABASE IF NOT EXISTS <database name>;
CREATE EXTERNAL TABLE IF NOT EXISTS <database name>.<table name>
(
	field1 STRING, 
	field2 INT, 
	field3 FLOAT, 
	field4 DOUBLE, 
	...,
	fieldN STRING
) 
ROW FORMAT DELIMITED FIELDS TERMINATED BY '<field separator>' 
LINES TERMINATED BY '<line separator>' 
STORED AS <format file> LOCATION '<storage location>'
TBLPROPERTIES("skip.header.line.count"="1");
```

Here are the descriptions of the parameters that you need to specify:

- `<database name>`: the name of the database that you want to create.
- `<table name>`: the name of the table that you want to create within the specified database.
- `<field separator>`: the separator that delimits fields in the data file to be uploaded to the Hive table.
- `<line separator>`: the separator that delimits lines in the data file.
- `<storage location>`: If you do not specify LOCATION <storage location>, the database and the tables are stored in `hive/warehouse/` directory in the default container of the Hive cluster by default. If you want to specify the storage location, the storage location has to be within the default container for the database and tables.
- `<tblproperties("skip.header.line.count"="1")>`: If the data file has a header line, you have to add this property at the end of the create table query. Otherwise, the header line is loaded as a record to the table. If the data file does not have a header line, this configuration can be omitted in the query.

### How-to load data to Hive tables
-----------------------------------

```
LOAD DATA INPATH '<path to data>'
INTO TABLE <database name>.<table name>;
```