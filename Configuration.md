Tactical DQ is configured using the [`Box` table](Box-Table). Rows with `ObjectType = 'CONF'` contain configuration values. The configuration value itself is stored in either the `DefinitionText`, `DefinitionDecimal`, `DefinitionDate` or `DefinitionBit` column. The table below lists all configuration values and the definition column used:

ObjectName               |Content Type | Description / Usage
-------------------------|-------------|-----------
AgentCategoryName        |Text         | The category property for the [*Scheduler Agent Job*](Scheduler-Agent-Job) that schedules refresh tasks
AgentEnabled             |Bit          | When set to `1`, the [*Scheduler Agent Job*](Scheduler-Agent-Job) is configured as enabled when the [`AgentConfig` procedure](Scheduler-Agent-Job#AgentConfig-Procedure) is executed.
AgentIntervalMinutes     |Decimal      | The time frequency at which the [*Scheduler Agent Job*](Scheduler-Agent-Job) runs
AgentJobName             |Text         | The name that will be used when creating the [*Scheduler Agent Job*](Scheduler-Agent-Job). The full name of the job will be `[{DB Name}_{HomeSchema}_{HomePrefix}{AgentJobName}]`
:star:HomePrefix         |Text         | Most TDQ Objects have this prefixed to their name. E.g., if 'dqina_', the Box Table would be called 'dqina_Box' This is used during pack and unpack procedures.
:star:HomeSchema         | Text         | Most TDQ Objects are created in this schema.
License                  |Text         | The user license agreement which applies to TDQ
MailErrorAddress         |Text         | When MailErrorReporting=1, this email address is sent error summaries
MailErrorReporting       |Bit          | When =1, error summaries are emailed to the address configured in MailErrorAddress
MailFromAddress          |Text         | The email address that mail sent by TDQ will be from
MailFromName             |Text         | The name that will appear in the from line of emails sent by TDQ
MailProfileDescription   |Text         | Description of the DB Mail profile used by TDQ, to help identify it
MailProfileName          |Text         | Name of the DB Mail profile. Used to tell the mail profile apart from other uses
MailServerAddress        |Text         | The host name of the mail server
MailServerPort           |Decimal      | The port of the mail server, typically 25 for SMTP
MailServerSSL            |Bit          | If set to 1, SSL will be used for the mail server connection
MailServerType           |Text         | The protocol used by the mail server. Either 'SMTP' or 'IMAP'.
MailTemplateMeasureError |Text         | This is an email template. This template is used when sending error emails when a measure refresh fails
:star:MeasureViewPattern | Text         | A *pattern*, compatible with [T-SQL "LIKE" predicates](https://docs.microsoft.com/en-us/sql/t-sql/language-elements/like-transact-sql?view=sql-server-ver15), that is used to identify which views are TDQ Measures. This is combined with the HomeSchema and HomePrefix. For example, if `HomeSchema='dbo'`, `HomePrefix='tdq_'`, and `MeasureViewPattern=measure[_]%`, then all views with the name dbo.tdq_measure_* are assumed to be TDQ measures
RefreshPolicyDefault     |Text         | The default refresh policy for measure views when they do not define one. See Adding Measures and Refresh Policy sections
RefreshTimeOffsetDefault |Decimal      | The default refresh time offset for measure views when they do not define one. See Adding Measures and Refresh Policy sections
ReportHistoryDays        |Decimal      | The maximum number of days for historical reporting outputs. This helps limit report refresh time.
SchedulerMaxParallelRefreses  | Decimal      | The maximum number of simultaneous refresh tasks
WorkingTimezoneName      |Text         | The timezone name for people who use TDQ (as opposed to the timezone set on the server, which is usually UTC). See https://en.wikipedia.org/wiki/List_of_time_zone_abbreviations for a list

## Email Templates

TDQ supports parametrised email templates to simplify core code and allow customisation of the messaging. The [`EmailSend` Procedure](MailSendProc) can take an [`Box` table](Box-Table) `ObjectName` as a `@TemplateName` parameter. The supplied value must correspond to an row above, otherwise the procedure will exit in error. The `DefinitionText` is parsed as follows:


- Anything escaped with a `\` (e.g. `\$PARAMETER1$` or `\\n`) is ignored

- `$PARAMETERn$` (where n is 1 to 5): Replaced with supplied `@Parameter1` to `@Parameter5` values.

- `\n\r`, `\n`, `\r` replaced with CRLF’s (in that order)

- `\t` replaced with tab characters

> :warning:
> 
> Any instance of a double backslash `\\` will be substituted with a single backslash `\`

See the [`EmailSend` Procedure](MailSendProc) for further details.