The `Unpack` Procedure reteieves TDQ object create scripts from the [`Box` table](Box-Table) and executes them. Auto-executing procedures, such as `AgentConfig` procedure are also executed after creation. The procedure is as follows:

1. Retrieve all `BinaryContent` for Objects in the [`Box` table](Box-Table) with `ObjectType IN ('CODE','TABL','MESR')`
2. Decompress and execute each Object according to the `Sequence`
3. Any objects with `<autoExecute>true<autoExecute>` in their XML metadata are executed