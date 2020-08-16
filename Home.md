# How to use

## Need

* [mysql-connector](https://dev.mysql.com/downloads/connector/j/)

* [dbcp2](https://commons.apache.org/proper/commons-dbcp/download_dbcp.cgi)

## Start

### Add table

* First step

Create your table in code with [DatabaseTablesRegister](https://warzoumc.github.io/DatabaseLib/javadoc/fr/warzou/databaselib/tables/DatabaseTablesRegister.html)

 * * Create a table register.

`DatabaseTablesRegister register = new DatabaseTablesRegister(host, username, password, groupName, tableName, newCallOnReload, noStorage);`

 * * Add line

`register.registry(...);`

* Second step

You need to use [DatabaseTable#add(Object id, DatabaseTablesRegister databaseTablesRegister)](https://warzoumc.github.io/DatabaseLib/javadoc/fr/warzou/databaselib/tables/DatabaseTable.html#add(java.lang.Object,fr.warzou.databaselib.tables.DatabaseTablesRegister))

`new DatabaseTable().add(table_id, register);` (`table_id` it's a object (int, string, class, ...) used to get your table from [DatabaseAutoLoader#get(Object id)](https://warzoumc.github.io/DatabaseLib/javadoc/fr/warzou/databaselib/autosave/DatabaseAutoLoader.html#get(java.lang.Object))).

Now your table is setup.

### Load db

You need to use [DatabaseAutoLoader](https://warzoumc.github.io/DatabaseLib/javadoc/fr/warzou/databaselib/autosave/DatabaseAutoLoader.html)

In first create a instance au DatabaseAutoLoader.

`DatabaseAutoLoader databaseAutoLoader = new DatabaseAutoLoader()`

Now you just need to do DatabaseAutoLoader#init() and DatabaseAutoLoader#load(long save)

## Use your table

### Get information in a table

You need to obtain the Database object.

To to that you could use [DatabaseAutoLoader#get(Object id)](https://warzoumc.github.io/DatabaseLib/javadoc/fr/warzou/databaselib/autosave/DatabaseAutoLoader.html#get(java.lang.Object))

`Database database = databaseAutoLoader.get("random id");`

Now you can get all value in your table with the different getters in Database.

### Interact with the values in the table

You need again Database object.

Now you could : 
* add line with [Database#add(LinkedList<Object> values)](https://warzoumc.github.io/DatabaseLib/javadoc/fr/warzou/databaselib/Database.html#add(java.util.LinkedList))
* delete line with [Database#delete(LinkedList<Object> values)](https://warzoumc.github.io/DatabaseLib/javadoc/fr/warzou/databaselib/Database.html#delete(java.util.LinkedList))
* modify line with [Database#modify(LinkedList<Object> values, LinkedList<Object> newValues)](https://warzoumc.github.io/DatabaseLib/javadoc/fr/warzou/databaselib/Database.html#modify(java.util.LinkedList,java.util.LinkedList))

To have more help go on discord [![Discord](https://img.shields.io/discord/577196219252604942.svg?label=&logo=discord&logoColor=ffffff&color=7389D8&labelColor=6A7EC2)](https://discord.gg/5xQPmD2) and [readethedocs](https://warzoumc.github.io/DatabaseLib/javadoc/index.html).