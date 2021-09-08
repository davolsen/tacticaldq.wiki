The Box Table stores configuration parameters, core object definitions, and measure viewsl referred to generically as "Objects"

| Column | Type | Usage and Interpretation
|--------|------|----
| `ObjectName` | `nvarchar(128)`, Primary Key | The name of the object, used to locate it in the table.
| `ObjectType` | `char(4)`. | One of four values:<br><br>`CONF`: Configuration parameter. The value is stored in one of the *Definition* columns.<br>`CODE`: Stored procedure, function or view definition script, *compressed*[^1] and stored in `DefinitionBinary`<br>`TABL`: Table definition script, , *compressed*[^1] and stored in `DefinitionBinary`<br>`MESR`: A measure view definition, *compressed*[^1] and stored in `DefinitionBinary`
| `ObjectSequence` | `tinyint` | Relevant for `CONF` and `TABL` objects. The ascending order in which objects must be created. This is used by the [`Unpack` procedure](Unpack-Procedure). `CONF` items, the [`Box` table](Box-Table) and the [`Unpack` procedure](Unpack-Procedure) have an `ObjectSequence` of `0` and are ignored by the [`Unpack` procedure](Unpack-Procedure).
| `DefinitionBinary` | `varbinary(8000)` | Used by `CODE`, `TABL` and `MESR` objects to store their definitions.
| `DefinitionText`<br>`DefinitionDecimal`<br>`DefinitionDate`<br>`DefinitionBit` | `nvarchar(4000)`<br>`decimal(19,5)`<br>`datetimeoffset(0)`<br>`bit`<br>All nullable | Used by `CONF` objects to store their values.

[^1] *Compressed* means passed through SQL Server function `COMPRESS()`