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

Now your table is setup.

### Load db

You need to use [DatabaseAutoLoader](https://warzoumc.github.io/DatabaseLib/javadoc/fr/warzou/databaselib/autosave/DatabaseAutoLoader.html)

In first create a instance au DatabaseAutoLoader.

`DatabaseAutoLoader databaseAutoLoader = new DatabaseAutoLoader()`

Now you just need to do DatabaseAutoLoader#init() and DatabaseAutoLoader#load(long save)

## Use your table

# Get information in a table

You need to obtain the Database object.

To to that you could use [DatabaseAutoLoader#get(Object id)](https://warzoumc.github.io/DatabaseLib/javadoc/fr/warzou/databaselib/autosave/DatabaseAutoLoader.html#get(java.lang.Object))

`Database database = databaseAutoLoader.get("random id");`

Now you can get all value in your table with the different getters in Database.

# Interact with the values in the table