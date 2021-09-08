Measures are views in SQL, augmented with an embedded XML metadata block. Create a view with the following pattern:

    CREATE OR ALTER VIEW [{HomeSchema}].[{HomePrefix}{MeasureViewPattern}]{unique token} AS
    /*<measure>
    <id>{uniqueidentifier}</id>
    <code>{Measure Code}</code>
    <description>{Description of measure}</description>
    <refreshPolicy>{Continuous|Hourly|Daily|Mo|Tu|We|Th|Fr|Sa|Su}</description>
    <refreshTimeOffset>{HH:mm}</description>
    </measure>*/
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

Take special note of the XML embedded in a comment. This is metadata that is required by TDQ:

> :warning: Warning
> 
> tags are \<caseSensitive\>

- `<id>{uniqueidentifier}</id>` stands for a GUID to track the measure even if the Measure Code changes. Use may the TSQL function `PRINT NEWID()` to generate one.

- `<code>{Measure Code}</code>` stands for the unique organisation meaningful measure code.

- `<description>{Description of measure}</description>` stands for a organisation meaningful description of the data quality problem identified by the measure.

- `<refreshPolicy>` and `<refreshTimeOffset>` control the frequency and timing at which measurements are taken. See details below.

### Refresh Policy and Time Offset

The combination of `<refreshPolicy>` and `<refreshTimeOffset>` tags in the measure metadata determine the *earliest* time when a measure is next refreshed (This can be checked in the view column [`Measures.NextRefresh`](MeasuresView)). When the [scheduling agent job](AgentJob) runs, any measures that meet the conditions for refresh are scheduled by putting them in the measure [`MeasurementJobs`](MeasurementJobsQueue) queue.

`<refreshPolicy>` is one of ten options. `<refreshTimeOffset>` is a time in the format `HH:mm`, the meaning of which depends on the choice of `<refreshPolicy>`.

| Refresh Policy               | Time Offset Meaning   | Description                                                                                                    |
|------------------------------|-----------------------|----------------------------------------------------------------------------------------------------------------|
| `Hourly`                     | Minutes past the hour | A new measurement will be taken each hour, but no earlier than the number of minutes past the hour.            |
| `Daily`                      | Time of day           | A new measurement will be taken each day, but no earlier than the time of day                                  |
| `Mo` \| `Tu` \| `We` \|`Th` \| `Fr` \| `Sa` \| `Su` | Time of day | A new measurement will be taken once a week on the given day, no earlier than the given time of day. |
| `Continuous`                 | Time between refreshes | A new measurement will be taken once the time since the last measurement is greater than the minimum wait time |

The *actual* time a measure is refreshed depends on:

a. The [scheduling agent job](AgentJob), which runs at a set frequency ([Config](Configuration) value `AgentIntervalMinutes`). If the combination of `<refreshPolicy>` and `<refreshTimeOffset>` are not aligned to this frequency, then refresh will be delayed until the next time the job is run.
b. The [`MeasurementJobs` queue](MeasurementJobsQueue), which is a First-in-first-out queue. Refresh will be delayed if there jobs ahead in the queue, and the maximum number of allowed simultaneous refreshes are currently underway ([Config](Configuration) value `SchedulerMaxParallelRefreshes`).

#### Example Scenarios

| Scenario                                                                                                                                                                                                                                                                             | Refresh Policy | Time Offset |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------|-------------|
| Measurement is taken on a production data copy that is refreshed overnight. The measurement should be taken after source data refresh before business hours.                                                                                                                         | `Daily`          | `06:00`       |
| Measurement is taken from a production copy of a particularly large source data is only refreshed on the weekend. Measurement should be taken early in the morning to ensure it’s ready before business hours.                                                                       | `Mo`         | `03:00`       |
| Measurement is taken on a data warehouse that is progressively refreshed multiple times a day, and frequent quality measurement is desired. To ensure a load of jobs do not stack up on the hour, the measurement refresh should be delayed until at least 15 minutes after the hour | `Hourly`         | `00:15`       |
| Measurement is taken on a near real-time copy of production                                                                                                                                                                                                                          | `Continuous`     | `00:30`       |
| A measurement should be taken at least every 12 hours, regardless of the time of day.                                                                                                                                                                                                | Continuous     | 12:00       |
> :warning: Warning
>
> The Refresh policies Hour, Daily, and Mon-Sun do not “catch up”. Read the next section carefully!

Because the refresh policy and time offset does not determine precisely when a measurement will be taken, some combinations can lead to measures not being taken even when they are expected to be. This is because the refresh policy and time offset effectively define a *time window*. If that time window has passed, the `Schedule` Procedure will not schedule a measurement if the *time window* closes. There is no built-in "catch up". Some example scenarios follow:

- With `Daily` and `23:30`, if the server was rebooted just before 11:30pm and did not completely start up > until after 12am, the window has closed. The next measurement attempt would be after 11:30pm.

- With `Sun` and `03:00`, if the measurement was returning an error which was not resolved until Monday, the  measurement would not be reattempted until the following Sunday morning.

- With `Hourly` and `00:45`, If the scheduling agent job only runs the `Schedule` Procedure every 30 minutes then a measurement will **never be taken** because the check will be performed at 30 minutes past the hour too early, then again on the hour which is too late for last hour and too early for the current hour

- :no_entry: With `Hourly` and `01:00` or greater, a **measurement will never be taken**. This is because the interpretation is "Every hour, one hour past the hour".

By contrast `Continuous` always “catches up”. Regardless of when the last successful refresh occurred, if it was *at least* `<refreshTimeOffset>` minutes ago, a new measurement will re-scheduled.