## Main Loop

The main loop of TDQ is as follows:

1. The *Scheduler Agent Job* executes the `Schedule` Procedure
2. The `Schedule` Procedure uses the `Measures` View and [`Measurements` table](Measurements-Table) to determine which measurements to refresh.
    1. Technically this is done by starting a “Conversation” on the *Scheduler Service*
    2. The `Measures` View calculates the earliest refresh date and time using the `<refreshPolicy>` and `<refreshTimeOffset>`.
    3. If the earliest refresh date is in the past, a measurement refresh job “Message” is added to the *MeasurementJobs Queue*
2. When an message is added to the `MeasurementJobs` queue, the `RefreshFromQueue` Procedure is executed
    1. The [`RefreshFromQueue` procedure](Refresh-Procedure) takes the next job off the `MeasurementJobs` Queue and fires the [`Refresh` procedure](Refresh-Procedure)
    2. If there are more messages in the queue, the *RefreshFromQueue Procedure* will be executed again within an interval of approximately five seconds, to a set maximum limit of simultaneous executions set by the `MaxParallelMeasurements` configuration parameter (in the [`Box` table](Box-Table))

# Objects

- #### Tables and Views
	- [`Box` table](Box-Table): Configuration and code repository
		- [`BoxType` functions](Box-Table): A set of inline functions for getting configuration values from the `Box` table.
	- [`Measurements` table](Measurements-Table): Journal of measure refreshes
		- `ReportMeasurementsDetail` view: Case movements for each measurement
		- `ReportMeasurementsDaily` view: Daily summary of case movements
		- `ReportMeasurementsDailyXML` view: Daily summary of case movements in XML format
	- [`Measures` view](Measures-View): A dynamic list of the current measures
		- `ReportMeasureProperties` view: A name-value pair for each `<reportProperty>` for each measure
		- `ReportMeasurePropertiesXML` view: An XML version of `ReportMeasureProperties`
	- [`Cases` table](Cases-Table): Complete list of current records failing data quality tests
		- `CaseHistory` table: Complete list of previously resolved data quality cases
		- `ReportCases` view: Output of all current cases
		- `ReportCasesXML` view: Returns an XML object of current cases for each measure
	- [`Log` table](Log-Table): A journal of activities and errors
		- `ReportLog` view: An augmented view of the `Log` table with measure and measurement details
		- `ReportLogXML` view: An XML version of `ReportLog`
- #### Operational Logic
	- [`Refresh` procedure](Refresh-Procedure): Log that performs a measurement
		- `CasesMergeStatement` view: Generates an SQL statement to merge a temporary table with the `Cases` table.
		- `RefreshTempColumns` function: Returns a concatenated list of column names for a given temporary table.
		- `RefreshNext` procedure: Takes the next measure refresh job off the measurement queue and calls `Refresh`
	- [`Schedule` procedure](Schedule-Procedure): Examines the measures list and adds refresh jobs to the `MeasurementJobs` queue as required.
		- `ScheduleCurrent` view: Shows the measurement jobs currently in the queue.
	- [`MeasurementJobs` queue](MeasurementJobs-Queue): The Service Broker Queue that holds refresh jobs waiting to start.
		- `Scheduler` service: The Service Broker Service that adds and removes jobs from the `MeasurementJobs` queue
	- [`MailSend` procedure](MailSend-Procedure): Sends emails
	- [`RoundDate` function](RoundDate-Function): Takes a `datetimeoffset` parameter and returns it rounded to the hour or day. Usedby the `Measures` view and various reporting views.
- #### Reporting Specific
	- [`ReportCaseLists` view](ReportCaseLists-View): Returns a list of case lists, including their published status and suggested action
- #### Installation and Maintenance
	- [`Unpack` procedure](Unpack-Procedure): Extracts object create scripts from the `Box` table executes them
	- [`Pack` procedure](Pack-Procedure): Finds TDQ objects in the current database and stores them in the `Box` table, then executes the [`BootstrapScript` procedure](BootstrapScript-Procedure)
		- `PackTableDefinitions` view: Generates create scripts for tables.
	- [`BootstrapScript` procedure](BootstrapScript-Procedure): Generates a [Bootstrap script](Bootstrap-Script)
	- [`AgentConfig` procedure](AgentConfig-Procedure): Configures the SQL Agent job required by TDQ.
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