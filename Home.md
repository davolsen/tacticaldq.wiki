# Wait!

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the GNU General Public License for more details.

See the [License](License) page for details.

# Topics

Topics in this wiki are organised around the lifecycle of Tactical DQ.

![Diagram: https://github.com/davolsen/tacticaldq-diagrams/raw/main/Life%20Cycle.png](https://github.com/davolsen/tacticaldq-diagrams/raw/main/Life%20Cycle.png "Lifecycle")

### 0. [Introduction](Home#Introduction)
### 1. Installation and Configuration
   1. [Concepts](Concepts)
   2. [Installation](Installation)
   3. [Configuration](Configuration)
### 2. Operation
   1. [Adding *Measures*](Measure-Views)
   2. :star:[Refresh Schedule](Refresh-Schedule). This is the main Event Chain in TDQ
   3. [Reporting and Output](Reporting)
   3. [Cases Output](Cases-Output)
   4. [Troubleshooting](Troubleshooting)
### 3. Extension and Replication
   1. [Architecture](Architecture)
   2. [Bootstrap Generation](Replication#GenerateBootstrapScript-procedure)
### 4. [Decommissioning](Teardown-Procedure)

Also see [Comparison to DQ-in-a-box](DQiaB-Comparison)

# Introduction

Tactical DQ is a lightweight low overhead data quality monitoring tool fully contained within an instance of Microsoft SQL Server. The *Tactical* in Tactical DQ emphasises low cost fast setup for a fixed lifespan. Uses cases are:

- Data Migration: A software upgrade project which includes a data migration stream. TDQ is used to drive data quality improvements before migration and go-live.
- BI stack upgrade: New data quality standards are required for a new or upgraded reporting stack. TDQ is used to drive data quality improvements during development and uplift.
- Integration debugging: An integration point between two pieces of business software is failing due to data quality issues. TDQ can be used to help identify process issues and defects.
- Stop-gap DQ: There is no existing master data management software or business processes. TDQ can be used as an interim solution while business processes are built out.

Tactical DQ is not intended to be a fully featured robust production-ready data quality solution.

## Key Features

- **Single script setup**: Uses a single [“bootstrap script”](Installation#Bootstrap-Script) to deploy into a SQL server. No file management required.
- **Easy redeployment across environments**: Generate a [“bootstrap script”](Installation#Bootstrap-Script) that mirrors the current environment, on demand.
- **Simple measure management**: Creating measures is simple and flexible, with embedded XML metadata for portability.
- **Parallel background job management**. Uses SQL Server’s native [Message Queues and Service Broker](https://docs.microsoft.com/en-us/sql/database-engine/configure-windows/sql-server-service-broker?view=sql-server-ver15) to manage measurement tasks as parallel background jobs, in conjunction with SQL Server Agent for scheduling.
- **Point-in-time history**: Uses SQL Server’s native Temporal “System-Versioned” table features to allow detailed progress reporting while minimising storage requirements.
- **XML report generation**: Outputs XML formatted reporting and case lists for consumption directly into BI and reporting software, for storage as a file.
- **Email notifications**: Uses SQL Server’s native DB Mail to deliver notifications of changes to case lists and internal errors.
- **Built-in source code management**: Maintains its own code repository within the database

## Requirements

- **SQL Server 2016** or later
- **SQL Server Agent** and **Service Broker** enabled
- Email required **DB Mail** enabled with **Service Based Authentication** configured
- The TDQ maintainer will require **sysadmin** privileges on the SQL Server instance

