This procedure finds all TDQ objects and packs them into the [`Box` table](Box-Table). 

The `Pack` procedure takes a parameter `@GenerateBootstrapScript`, which when set to `1` (default) will execute the [`GenerateBootstrapScript` procedure](Installation#GenerateBootstrapScript-Procedure).

The procedure follows these steps:

1. All objects in `sys.sql_modules` with a `name` that matches the pattern `[{HomeSchema}].[{HomePrefix}%]`, where `{HomeSchema}` and `{HomePrefix}` are the [Config](Configuration) values.
   - Objects that also match the pattern `[{HomeSchema}].[{HomePrefix}{MeasurePattern}]` are identified as [*Measure Views*](Measure-Views) and marked as `MESR`, where `{MeasureViewPattern}` is a [Config](Configuration) value.
   - Otherwise, Objects will be procedures, functions and views and are considered `CODE`
   - Any instance of `[{HomeSchema}]` and `[{HomePrefix}]` in the code are replaced with `'$schema$'` and `'$prefix$'` respectively.
   > :warning:
   >
   > The replacement of {HomeSchema} with `'$schema$'` and {HomePrefix} with `'$prefix$'` in the code stored in the [`Box` table](Box-Table) is necessary so that TDQ can be installed in another environment with different schema and prefix
   > Thismeans that the use of encapsulated [Square].[Brakets] in TDQ code is **required**.
   > See [Installation](Installation) for details.
2. All object lengths are checked to ensure they are 4000 characters or less. This limitation is due to the use of `nvarchar(4000)` variables for dynamic SQL execution. An exception is raised if any objects have more than 4000 characters. Note that this applies after the replacement of {HomeSchema} and {HomePrefix} described in step 1, which will often result in a definition slightly longer than that which is stored in the database.
3. All rows with the `ObjectType` of `'CODE'` or `'MESR'` are deleted from the [`Box` table](Box-Table)
4. The objects found in step 1 are compressed (see [`COMPRESS`](https://docs.microsoft.com/en-us/sql/t-sql/functions/compress-transact-sql?view=sql-server-ver15)) and inserted in the [`Box` table](Box-Table) as `DefinitionBinary`.
   - The `ObjectName` column is populated using the name of the object in the database, with the first *n* characters stripped, where *n* is the length of the `HomePrefix` [Config](Configuration) value.
5. All rows with the `ObjectType` of `TABL` are deleted from the [`Box` table](Box-Table)
6. Table definitions from the [`PackTableDefinitions` view](Pack-Procedure#PackTableDefinitions-View] are inserted into the [`Box` table](Box-Table) as `DefinitionBinary`
   - As with step 1, instances of `[{HomeSchema}]` and `[{HomePrefix}]` in the code are replaced with `'$schema$'` and `'$prefix$'`. This will apply to the name of the object only.
   - As in step 4, the definitions are compressed.
7. The transaction is committed
8. If `@GenerateBootstrapScript` was set to `1` the [`GenerateBootstrapScript` procedure](Installation#GenerateBootstrapScript-Procedure) is executed.

All updates to the [`Box` table](Box-Table) are wrapped in a [transaction](https://docs.microsoft.com/en-us/sql/t-sql/language-elements/transactions-transact-sql?view=sql-server-ver15), so if any errors are encountered, such as an object with a definition longer than 4000 characters, the transaction is rolled back and no changes are made.

# `PackTableDefinitions` View

This view finds Tactical DQ tables and generates a definition script for them. TDQ tables are identified by name, following the pattern `[{HomeSchema}].[{HomePrefix}%]`, where `{HomeSchema}` and `{HomePrefix}` are the [Config](Configuration) values.

Included in the definition script are all columns and their type, primary key, identity definitions, defaults, temporal table definitions, and indexes.

## Schema

|Column              |Type              | Usage and Interpretation
|--------------------|------------------|-------------------------
|`TableName`|`nvarchar(128)` | The name of the object in the database
|`TableDefinition`|`nvarchar(4000)`|An SQL script that when executed, would create the table