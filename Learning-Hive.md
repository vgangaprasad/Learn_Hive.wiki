# **Welcome to the Learn_Hive wiki!**


## Tables
### Managed Tables or Internal Tables
Hive creates managed tables by default and internal Hive processes manages the Files, metadata and statistics. 

Managed table is stored under the hive.metastore.warehouse.dir path property, by default in a folder path similar to /apps/hive/warehouse/databasename.db/tablename/. 

You can override the default location by using the location property while creating table.

**Dropping Managed table.**

If a managed table or partition is dropped, the data and metadata associated with that table or partition are deleted. 

### External Tables
