# Kettle Mssql Bulkloader plugin

This plugin leverages the BulkCopy class of the Mirosoft JDBC driver. \
It creates an in memory file, the size is specified by using the batch field. When the batch size is reached the BulkCopy command is executed to load the file. This process is in general faster then using a table output step.\ 
Internally a delimiter is used to separate the fields. following separator is currently coded into the step ",§;" this combination will in most cases not collide with data inside fields. 


## Known limitations
* Memory hungry step
* Empty strings are inserted as NULL
