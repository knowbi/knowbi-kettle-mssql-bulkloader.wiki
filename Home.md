# Kettle Mssql Bulkloader plugin

This plugin leverages the BulkCopy class of the Mirosoft JDBC driver. \

It utilises `SQLServerBulkCSVFileRecord` class, for more information about usage and limitation read the Microsoft [docs](https://docs.microsoft.com/en-us/sql/connect/jdbc/using-bulk-copy-with-the-jdbc-driver?view=sql-server-ver15#sqlserverbulkcsvfilerecord).

It creates an in memory file, the size is specified by using the batch field. When the batch size is reached the BulkCopy command is executed to load the file. This process is in general faster then using a table output step.\ 
Internally a delimiter is used to separate the fields. following separator is currently coded into the step ",§;" this combination will in most cases not collide with data inside fields. 


## Known limitations
* Memory hungry step
* Empty strings are inserted as NULL
* No newline support in delimited fields (see Microsoft docs)

