## Main Loop

The main loop of TDQ is as follows:

1. The [Scheduler Agent Job](Scheduler-Job) executes the [`Schedule` procedure](Schedule-Procedure)
2. The [`Schedule` procedure](Schedule-Procedure) uses the `Measures` View and [`Refreshes` table](Refreshes-Table) to determine which measures should be queued for a refresh.
    1. Technically this is done by starting a "Conversation" on the [Scheduler Service](Schedule-Procedure)
    2. The [`Measures` view](Measures-View) calculates the earliest refresh date and time using the `<refreshPolicy>` and `<refreshTimeOffset>` metadata tags.
    3. If the earliest refresh date is in the past, a refresh task "Message" is added to the [`RefreshesPending` queue](Schedule-Procedure)
2. When an message is added to the [`RefreshesPending` queue](Schedule-Procedure), the [`RefreshFromQueue` procedure](Refresh-Procedure) is executed
    1. The [`RefreshFromQueue` procedure](Refresh-Procedure) takes the next task off the `RefreshesPending` Queue and fires the [`Refresh` procedure](Refresh-Procedure)
    2. If there are more messages in the queue, the [`RefreshFromQueue` procedure](Refresh-Procedure) will be executed again within an interval of approximately five seconds, to a set maximum limit of simultaneous executions set by the `MaxParallelRefreshes` [configuration](Configuration) parameter.

# Objects

- #### Tables and Views
	- [`Box` table](Box-Table): Configuration and code repository
		- [`BoxType` functions](Box-Table): A set of inline functions for getting configuration values from the `Box` table.
	- [`Refreshes` table](Refreshes-Table): Journal of measure refreshes
		- `ReportRefreshesDetail` view: Case movements for each refresh
	- [`Measures` view](Measures-View): A dynamic list of the current measures
		- `ReportMeasureProperties` view: A name-value pair for each `<reportProperty>` for each measure
		- `ReportMeasurePropertiesXML` view: An XML version of `ReportMeasureProperties`
	- [`Cases` table](Cases-Table): Complete list of current records failing data quality tests
		- `CasesResolved` table: Complete list of previously resolved data quality cases
		- `ReportCases` view: Output of all current cases
		- `ReportCasesXML` view: Returns an XML object of current cases for each measure
		- `ReportCasesDaily` view: Daily summary of case movements
		- `ReportCasesDailyXML` view: Daily summary of case movements in XML format
	- [`Log` table](Log-Table): A journal of activities and errors
		- `ReportLog` view: An augmented view of the `Log` table with measure and refresh details
		- `ReportLogXML` view: An XML version of `ReportLog`
- #### Operational Logic
	- [`Refresh` procedure](Refresh-Procedure): Logic that refreshes a measure
		- `RefreshMergeStatement` view: Generates an SQL statement to merge a temporary table with the `Cases` table.
		- `RefreshTempColumns` function: Returns a concatenated list of column names for a given temporary table.
		- `RefreshNext` procedure: Takes the next measure refresh task off the queue and calls the [`Refresh` procedure](Refresh-Procedure)
	- [`Schedule` procedure](Schedule-Procedure): Examines the measures list and adds refresh tasks to the `RefreshesPending` queue as required.
		- `ScheduleCurrent` view: Shows the refresh tasks currently in the queue.
	- [`RefreshesPending` queue](Schedule-Procedure): The Service Broker Queue that holds refresh tasks waiting to start.
		- `Scheduler` service: The Service Broker Service that adds and removes tasks from the `RefreshesPending` queue
	- [`MailSend` procedure](MailSend-Procedure): Sends emails
	- [`RoundDate` function](RoundDate-Function): Takes a `datetimeoffset` parameter and returns it rounded to the hour or day. Usedby the `Measures` view and various reporting views.
- #### Reporting Specific
	- [`OutputCaseLists view](Cases-Output#OutputCaseLists-View): Returns a list of case lists, including their published status and suggested action
- #### Installation and Maintenance
	- [`Unpack` procedure](Unpack-Procedure): Extracts object create scripts from the `Box` table executes them
	- [`Pack` procedure](Pack-Procedure): Finds TDQ objects in the current database and stores them in the `Box` table, then executes the [`GenerateBootstrapScript` procedure](Installation#Bootstrap-Script)
		- `PackTableDefinitions` view: Generates create scripts for tables.
	- [`GenerateBootstrapScript` procedure](Installation#Bootstrap-Script): Generates a [Bootstrap script](Installation#Bootstrap-Script)
	- [`AgentConfig` procedure](AgentConfig-Procedure): Configures the SQL Agent Job required by TDQ.
	- [`SchedulerConfig` procedure](SchedulerConfig-Procedure): Configures the Service Broker objects required by TDQ
	- [`MailConfig` procedure](MailConfig-Procedure): Configures DB Mail
	- [`Teardown` procedure](MailConfig-Procedure): Drops all TDQ objects from the database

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
- Naming follows a general-to-specific naming. For example, the reporting view for daily case statistics is "ReportCasesDaily", rather than "DailyCasesReport". This helps in sorting and discovery.
- Table and view names are either a noun like "Box" or "Log", or use a plural for the item type they store, like "Refreshes" and "Cases"
- Primary and foreign key columns are prefixed with the table name e.g. `CaseID`

### Coding Style

Due to the 4000 character limit imposed by the source code management approach, coding style strikes a balance between being space efficient but still readable.

- Few empty line breaks are used, typically only to group major sections of code
- Major comments are made as `PRINT` statements, to aide in interpretation and debugging
- All statements are semicolon terminated`;`
- Syntactic sugar such as `AS` in type declarations and join aliases is typically avoided
- For aliased and calculated columns in queries, the column name followed by ‘=’ and the calculation statement is used, as opposed to putting the alias last. E.g. `SELECT ColumnName =1+1;`, vs. `SELECT 1+1 AS ColumnName;`"
- Variables are declared as late as possible as close to the code that uses them, rather than in a big block at the top
- Variable declaration includes value assignment in a single line, where possible (e.g. `DECLARE @v int = 1;`)
- Variable type names, assignments, join predicates, are tab aligned when they appear in subsequent lines
- `nvarchar` is always used in preference to `varchar`, except where mandated
- `datetimeoffset` is always used in preference to other date and time types, except where `datetime2` is mandated (e.g. Temporal table system time columns)