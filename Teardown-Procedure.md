The `Teardown` procedure drops all Tactical DQ objects from the database. In general, this means removing all objects from the current database with the pattern:

````
[{HomeSchema}].[{HomePrefix}{*}]
````

Where `{HomeSchema}` and `{HomePrefix}` are the [Config](Configuration) values in [`Box` table](Box-Table), and the {*} matches an `ObjectName` with a `ObjectType` of `CODE'`, `'MESR'` or `'TABL'`.

> :warning:
>
> Caution should be exercised if `@SchemaName` and `@Prefix` are too general. For example, if `@SchemaName='dbo'` and `@Prefix=''` would match all objects in the database. Non-TDQ objects should not be dropped because they won't match an `ObjectName` in the [`Box` table](Box-Table), but this scenario has not been extensively tested.

There are two parameters:

- **`@PackFirst`** (`bit`, default=`1`): Executes the [`Pack` procedure](Pack-Procedure) first, which saves all objects to the [`Box` Table](Box-Table) then outputs a [*Bootstrap Script*](Installation#Bootstrap-Script)
- **`@Confirm`** (`bit`, default=`0`): Must be set to `1` or the `Teardown` procedure will terminate immediately

The `Teardown` procedure then operates as following:

1. If `@Confirm=0`, an error is raised
2. If `@PackFirst=1` the [`Pack` procedure](Pack-Procedure) is executed
3. *System versioning* is disabled on the [`Cases` table](Cases-Table)
4. The [SQL Agent job](Scheduler-Agent-Job) is deleted
5. [Mail Profile and Mail Accounts](Email) are deleted
6. All Objects matching the pattern `[{HomeSchema}].[{HomePrefix}%]` are dropped, in order according to `ObjectSequence` from the [`Box` table](Box-Table).

> :warning: Irreversible
>
> This procedure cannot be reversed. If called with `@PackFirst=1` the schema will be preserved, but all data lost.

> :warning: Fault Intolerant
>
> If this procedure fails mid-process, TDQ may be left partially uninstalled. If may not be possible to execute this procedure repeatedly. Error logging may not occur. Manual removal may be necessary.