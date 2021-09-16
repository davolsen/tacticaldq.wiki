The *Bootstrap Script* installs and configures the Tactical DQ.

There are four sections to the bootstrap script:

1. The [license](License). Make sure you understand this!
2. Configuration section. Here you can set:
	a. `@SchemaName`: All TDQ objects are created in this schema. Set to `'dbo'` if objects should be created in the default schema.
	b. `@Prefix`: All TDQ objects are prefixed with this string. Combined with `@SchemaName`, this determines where TDQ objects are created. For example when `@SchemaName='dbo'` and `@Prefix='tdq_'` the [`Box` table](Box-Table) will be `[dbo].[tdq_Box]`.
    > :warning: Ensure TDQ is isolated
    >
    > To ensure there are no collisions with existing objects, set at least one of `@SchemaName` and `@Prefix` variables. The [`Pack`](Pack-Procedure) and [`Teardown`](Teardown-Procedure) procedures will assume **any objects meeting this pattern** are part of TDQ, which will have _seriously detrimental consequences_ if incorrect.
	c. `@Enabled`: When `1`, the [Scheduling Agent Job](Scheduling-Agent-Job) will be enabled and started. When `0` it is configured but will be disabled, and must be manually enabled.
3. There is an indented declaration of all the TDQ Objects, with some related minor tasks:
	a. If the [`Box` table](Box-Table) already exists, throw an error and exit
	b. Create a temporary table `#BoxTable` and insert all the TDQ objects into it
4. Finally there are a set of steps that create all the objects:
	a. Retrieve the the [`Box` table](Box-Table) object creation script in `#BoxTable` and execute it
	b. Insert the content of `#BoxTable` into the [`Box` table](Box-Table)
	c. Retrieve the [`Unpack` procedure](Unpack-Procedure) object creation script in `#BoxTable` and execute it
	d. Execute the [`Unpack` procedure](Unpack-Procedure). This creates all the TDQ objects and executes configuration procedures. See details in the [`Unpack` procedure](Unpack-Procedure).

## `GenerateBootstrapScript` procedure

Generates a bootstrap script from the [`Box` table](Box-Table) as print output. After executed, the output can be copied and pasted into a file, or query window.

There are three sections to the `GenerateBootstrapScript` procedure:

1. A series of print statements for sections 1 and 2 of the script
2. A cursor that iterates through the [`Box` table](Box-Table) printing lines corresponding to a values statement inserted into a temporary table
3. A series of print statements for section 4 of the scriptr.