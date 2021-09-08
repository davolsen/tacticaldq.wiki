# Bootstrap Script

The *Bootstrap Script* installs and configures the TDQ framework in the following steps:

1. Set the `@SchemaName` and `@Prefix` variables. These are where the framework will be installed.       
    > :warning: Ensure TDQ is isolated
    >
    > To ensure there are no collisions with existing objects, set at least one of `@SchemaName` and `@Prefix` variables. The `Pack` Procedure will assume **any objects meeting this pattern** are TDQ objects, which will have deterimental consequences if incorrect.
2. If the [`Box` table](Box-Table) already exists, throw an error and exit
3. Create a temporary table `#BoxTable` and insert all the TDQ objects into it
4. Reteieves the the [`Box` table](Box-Table) create script in `#BoxTable` and executes it
5. Inserts the content of `#BoxTable` into the [`Box` table](Box-Table)
6. Reteieves the [`Unpack` procedure](Unpack-Procedure) create script in `#BoxTable` and runs it
7. Executes the [`Unpack` procedure](Unpack-Procedure). This creates all the TDQ objects and executes configuration procedures. See details in the **Unpack Procedure** section.