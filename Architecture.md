## Main Loop

The main loop of TDQ is as follows:

1. The *Scheduler Agent Job* executes the `Schedule` Procedure
2. The `Schedule` Procedure uses the `Measures` View and [`Measurements` table](Measurements-Table) to determine which measurements to refresh.
    1. Technically this is done by starting a “Conversation” on the *Scheduler Service*
    2. The `Measures` View calculates the earliest refresh date and time using the `<refreshPolicy>` and `<refreshTimeOffset>`.
    3. If the earliest refresh date is in the past, a measurement refresh job “Message” is added to the *MeasurementJobs Queue*
2. When an message is added to the *MeasurementJobs Queue*, the 1RefreshFromQueue1 Procedure is executed
    1. The *RefreshFromQueue Procedure* takes the next job off the `MeasurementJobs` Queue and fires the [`Refresh` procedure](Refresh-Procedure)
    2. If there are more messages in the queue, the *RefreshFromQueue Procedure* will be executed again within an interval of approximately five seconds, to a set maximum limit of simultaneous executions set by the `MaxParallelMeasurements` configuration parameter (in the [`Box` table](Box-Table))

# Objects

- [`Box` table](Box-Table)
- [`Measurements` table](Measurements-Table)
- [`Cases` table](Cases-Table)
- [`Refresh` procedure](Refresh-Procedure)
- [`Unpack` procedure](Unpack-Procedure)

# Extension

## Style

TDQ uses a consistent design and coding style.

### Design Parsimony

- TDQ has as few Tables as possible and does not follow third normal form. Category and type tables are avoided. This simplifies interpretation of table data, and query design.
- Tables include the minimum data that must be persisted. Any data that can be derived, such as counts, is performed in views.
- A minimum of programmable objects (stored procedures and functions) is included. Some common code is duplicated repeatedly (for example logging code), but this aids in readability.
- Foreign key relationships are not included in the schema. Their utility is limited beyond placing undesirable constraints.

### Naming Conventions

- Object, Column and Variables names are `CamelCase`
- Names are descriptive but concise, and avoid abbreviations. Common initialisms such as ID or No. are still used.
- The type of a variable is not included as part of its name
- Naming follows a general-to-specific naming. For example, the reporting view for daily measurement statistics is “ReportMeasurementsDaily”, rather than DailyMeasurementReport. This helps in sorting and discovery.
- Table and view names are either a noun like “Box” or “Log”, or use a plural for the item type they store, like “Measurements” and “Cases”
- Primary and foreign key columns are prefixed with the table name e.g. `CaseID`

### Coding Style

Due to the 4000 character limit imposed by the source code management approach, coding style strikes a balance between being space efficient but still readable.

- Few empty line breaks are used, typically only to group major sections of code
- Major comments are made as `PRINT` statements, to aide in interpretation and debugging
- All statements are semicolon terminated`;`
- Syntactic sugar such as `AS` in type declarations and join aliases is typically avoided
- For aliased and calculated columns in queries, the column name followed by ‘=’ and the calculation statement is used, as opposed to putting the alias last. E.g. `SELECT ColumnName =1+1;`, vs. `SELECT 1+1 AS ColumnName;`”
- Variables are declared as late as possible as close to the code that uses them, rather than in a big block at the top
- Variable declaration includes value assignment in a single line, where possible (e.g. `DECLARE @v int = 1;`)
- Variable type names, assignments, join predicates, are tab aligned when they appear in subsequent lines
- `nvarchar` is always used in preference to `varchar`, except where mandated
- `datetimeoffset` is always used in preference to other date and time types, except where `datetime2` is mandated (e.g. Temporal table system time columns)