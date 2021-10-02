*Refresh Schedule* refers to the main event chain in TDQ that collects data.

![Diagram: https://raw.githubusercontent.com/davolsen/tacticaldq-diagrams/main/Refresh Schedule.png](https://raw.githubusercontent.com/davolsen/tacticaldq-diagrams/main/Refresh%20Schedule.png "Refresh Schedule")

In summary:

1. The [Scheduler Agent Job](Scheduler-Agent-Job) periodically executes the [`Schedule` procedure](Schedule-Procedure), according to the [configured](Configuration) timing.
2. The [`Schedule` procedure](Schedule-Procedure) adds a *refresh tasks* (using the [`Scheduler` Service Broker Service](Refresh-Schedule#Scheduler-Service-Broker-Service)) to the [`RefreshesPending` Service Broker Queue](Refresh-Schedule#RefreshesPending-Service-Broker-Queue) for each [*Measure*](Measure-Views) that is ready for a refresh according to the [`Measures` view](Measures-View).
3. When a message is sent on the `RefreshesPending` Service Broker Queue](Refresh-Schedule#RefreshesPending-Service-Broker-Queue), the `RefreshFromQueue` procedure](Refresh-Procedure#RefreshFromQueue-Procedure) is *Activated* (automatically executed). This will occur multiple times when there are multiple Measures to refresh. See [below](
4. The `RefreshFromQueue` procedure](Refresh-Procedure#RefreshFromQueue-Procedure) *Receives* the *refresh task* and executes the [`Refresh` procedure](Refresh-Procedure)
5. The [`Refresh` procedure](Refresh-Procedure) gets the cases from the [*Measure view*](Measure-Views) and stores the results in the [`Cases` table](Cases-Table), also recording the event in the [`Refreshes` table](Refreshes-Table)

# `RefreshesPending` Service Broker Queue

A queue of *refresh tasks*. Each queue item has an XML payload with the Measure ID.

# `Scheduler` Service Broker Service

A *Service Broker Service* is a mechanism used to *Send* messages on the *Service Broker Queue* to which it is bound (in this case it is bound to the `RefreshesPending` Service Broker Queue. The [`Schedule` procedure](Schedule-Procedure) uses this service to add refresh tasks to the queue.