In Tactical DQ, *Measures* are [SQL Views](https://docs.microsoft.com/en-us/sql/t-sql/statements/create-view-transact-sql?view=sql-server-ver15), augmented with an embedded XML metadata block. For futher explanation of what a *Measure* **is**, see see [Concepts](Concepts). A *Measure View* is created with the following pattern:

    CREATE OR ALTER VIEW [{HomeSchema}].[{HomePrefix}{MeasureViewPattern}{unique token}] AS
    /*<Measure>
    <ID>{uniqueidentifier}</ID>
    <Code>{Measure Code}</Code>
    <Definition>{Description of measure}</Definition>
    <RefreshPolicy>{Continuous|Hourly|Daily|Mo|Tu|We|Th|Fr|Sa|Su}</Definition>
    <RefreshTimeOffset>{HH:mm}</Definition>
    </Measure>*/
    SELECT Column
    FROM Table
    WHERE Column=Value;

Where in the name of the view:

-  `{HomeSchema}`, `{HomePrefix}` and `{MeasureViewPattern}` are the [Config](Configuration) values in [`Box` table](Box-Table).

    > :warning: Warning
    > 
    > The schema, and the name of the view **must** be encapsulated with \[square brackets\], such as `[dbo].[tdq_XX001]`.
    > This is not strictly required for TSQL, but is required by the [`Pack`](PackProc) and [`Unpack`](Unpack-Procedure) procedures.
        
-   *{unique token}* is anything that makes the view name unique,
    such as a measure code. This has no impact on operation and reporting.

## XML Metadata

Take special note of the XML embedded in a comment. This is metadata that is required by TDQ:

> :warning: Warning
> 
> tags are \<UpperCamelCaseSensitive\>

- `<ID>{uniqueidentifier}</ID>` stands for a GUID to track the measure even if the Measure Code changes. Use may the TSQL function `PRINT NEWID()` to generate one.

- `<Code>{Measure Code}</Code>` stands for the unique organisation meaningful measure code.

- `<Definition>{Description of measure}</Definition>` stands for a organisation meaningful description of the data quality problem identified by the measure.

- `<RefreshPolicy>` and `<RefreshTimeOffset>` control the frequency and timing at which Refreshes are taken. See details below.

### Refresh Policy and Time Offset

The combination of `<RefreshPolicy>` and `<RefreshTimeOffset>` tags in the measure metadata determine the *earliest* time when a measure is next refreshed (This can be checked in the view column [`Measures.NextRefresh`](MeasuresView)). When the [Scheduling Agent Job](Scheduling-Agent-Job) runs, any measures that meet the conditions for refresh are scheduled by putting them in the measure [`RefreshesPending`](Schedule-Procedure) queue.

`<RefreshPolicy>` is one of ten options. `<RefreshTimeOffset>` is a time in the format `HH:mm`, the meaning of which depends on the choice of `<RefreshPolicy>`.

| Refresh Policy               | Time Offset Meaning   | Description                                                                                                    |
|------------------------------|-----------------------|----------------------------------------------------------------------------------------------------------------|
| `Hourly`                     | Minutes past the hour | The measure will be refreshed each hour, but no earlier than the number of minutes past the hour.            |
| `Daily`                      | Time of day           | The measure will be refreshed each day, but no earlier than the time of day                                  |
| `Mo` \| `Tu` \| `We` \|`Th` \| `Fr` \| `Sa` \| `Su` | Time of day | The measure will be refreshed once a week on the given day, no earlier than the given time of day. |
| `Continuous`                 | Time between refreshes | The measure will be refreshed once the time since the last refresh is greater than the minimum wait time |

The *actual* time a measure is refreshed depends on:

a. The [Scheduling Agent Job](Scheduling-Agent-Job), which runs at a set frequency ([Config](Configuration) value `AgentIntervalMinutes`). If the combination of `<RefreshPolicy>` and `<RefreshTimeOffset>` are not aligned to this frequency, then refresh will be delayed until the next time the task is run.
b. The [`RefreshesPending` queue](Schedule-Procedure), which is a First-in-first-out queue. Refresh will be delayed if there tasks ahead in the queue, and the maximum number of allowed simultaneous refreshes are currently underway ([Config](Configuration) value `SchedulerMaxParallelRefreshes`).

#### Example Scenarios

| Scenario                                                                                                                                                                                                                                                                             | Refresh Policy | Time Offset |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------|-------------|
| Production data is copied into the TDQ environment overnight. The measure should be refreshed after source data copy before business hours.                                                                                                                         | `Daily`          | `06:00`       |
| Production data is a particularly large source data is only copied into the TDQ environment during the weekend. The measure should be refreshed early in the morning to ensure it’s ready before business hours.                                                                       | `Mo`         | `03:00`       |
| Measure is based on a data warehouse that is progressively updated multiple times a day, and frequent measure refreshes are desired. To ensure a load of tasks do not stack up on the hour, the refresh should be delayed until at least 15 minutes after the hour | `Hourly`         | `00:15`       |
| Data is a near real-time copy of production, and frequent updates to the measure are desired throughout the day                                                                                                                                                                                                                          | `Continuous`     | `00:30`       |
| The measure should be refreshed twice daily at 12am and 12pm.                                                                                                                                                                                                | `Continuous`     | 12:00       |
> :warning: Warning
>
> The Refresh policies Hour, Daily, and Mon-Sun do not "catch up". Read the next section carefully!

Because the refresh policy and time offset does not determine precisely when a refresh will occur, some combinations can lead to measures not being refreshed even when they are expected to be. This is because the refresh policy and time offset effectively define a *time window*. If that time window has passed, the `Schedule` Procedure will not schedule a refresh if the *time window* closes. There is no built-in "catch up". Some example scenarios follow:

- With `Daily` and `23:30`, if the server was rebooted just before 11:30pm and did not completely start up > until after 12am, the window has closed. The next refresh attempt would be after 11:30pm.

- With `Sun` and `03:00`, if the refresh was returning an error which was not resolved until Monday, the refresh would not be reattempted until the following Sunday morning.

- With `Hourly` and `00:45`, If the `AgentIntervalMinutes` [Config](Configuration) value is set to `30` minutes then a **refresh will never occur** because the [Scheduling Agent Job](Scheduling-Agent-Job) will execute the [`Refresh` procedure](Refresh-Procedure) at 30 minutes past the hour, which is too early, then again on the hour, which is too late for the last previous hour and too early for the current hour. The `AgentIntervalMinutes` must be set to `15` minutes in this case.

- :no_entry: With `Hourly` and >=`01:00` a **refresh is impossible**, because this is interpreted as "Every hour, one hour past the hour". One hour past the hour is zero minutes past the next hour.

By contrast `Continuous` always "catches up". Regardless of when the last successful refresh occurred, if it was *at least* `<RefreshTimeOffset>` minutes ago, another refresh will re-scheduled.