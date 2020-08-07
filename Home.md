# How to use

## Start

### Add table

* First step

Create your table in code with [DatabaseTablesRegister](https://warzoumc.github.io/DatabaseLib/javadoc/fr/warzou/databaselib/tables/DatabaseTablesRegister.html)

 * * Create a table register.

`DatabaseTablesRegister register = new DatabaseTablesRegister(host, username, password, groupName, tableName, newCallOnReload);`

 * * Add line

`register.registry(...);`

* Second step

You need to use [DatabaseTable#add(Object id, DatabaseTablesRegister databaseTablesRegister)](https://warzoumc.github.io/DatabaseLib/javadoc/fr/warzou/databaselib/tables/DatabaseTable.html#add(java.lang.Object,fr.warzou.databaselib.tables.DatabaseTablesRegister))

`new DatabaseTable().add(your_unique_id, register);`