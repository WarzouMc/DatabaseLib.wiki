# DatabaseAutoLoader class :

> Package : [`autosave`](autosave)

# Constructor :

* Nop

# Methods :

* `Map<Object, [Database](Database)> init()`

   * This method init all current tables.

* `Map<Object, [Database](Database)> load(long save)`

  * Load all [Database](Database) and run Database AutoSave with `save` interval (if `save` <= 0, the interval became 5000ms)

* `Future<[DatabaseFullSaveInformation](DatabaseFullSaveInformation)> save()`
  
  * Save all [Database](Database).

* `Map<Object, [Database](Database)> get()`

  * Return Map of [Database](Database) whis his id.

* `[Database](Database) get(Object id)`

  * Return [Database](Database) from id.