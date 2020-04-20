# DataBase class :

> Package :
  [`databaselib`](databaselib)

## Constructors :
  * `String host, String user, String password, String name, DataBaseTable dataBaseTable`

## Methods :
  * `void load()`
    - This method allows to load the given table.

  * `LinkedList<Object> fullLineByReference(String reference)`
    - Return all values on line by the reference value.

  * `boolean exist(String referenceValue)`
    - Return `true` if the table contain this reference value.

  * `void add(LinkedList<Object> values)`
    - Add line into the table.

  * `void delete(LinkedList<Object> values)`
    - Delete line into the table.

  * `void modify(LinkedList<Object> values, LinkedList<Object> newValues)`
    - Modify line into the table.

  * `long getLong(Object referenceValue, String column)`
    - Get long for the `column` at reference value.

  * `int getInt(Object referenceValue, String column)`
    - Get int for the `column` at reference value.

  * `boolean getBoolean(Object referenceValue, String column)`
    - Get boolean for the `column` at reference value.

  * `String getString(Object referenceValue, String column)`
    - Get String for the `column` at reference value.

  * `Object get(Object referenceValue, String column)`
    - Get Object for the `column` at reference value (default method).

  * `DataBaseTableSaveInformation save()`
    - Save the table.