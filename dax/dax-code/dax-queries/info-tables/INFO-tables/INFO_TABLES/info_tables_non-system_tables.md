**This DAX query returns all tables in the semantic model, excluding system-generated tables based on the `SystemFlags` property returned by `INFO.TABLES()`.**

**For a description of the columns returned by `INFO.TABLES()`, see the official Microsoft documentation: <https://learn.microsoft.com/en-us/dax/info-tables-function-dax>**

```DAX
EVALUATE
	VAR InfoTables = SELECTCOLUMNS(
		INFO.TABLES(),
		"Id", [ID],
		"Name", [Name],
		"Description", [Description],
		"SystemFlags", [SystemFlags]
	)
	// Filter out system-generated tables based on the SystemFlags property.
	VAR NonSystemTables = FILTER(
		InfoTables,
		[SystemFlags] = 0
	)
	RETURN
		SELECTCOLUMNS(
			NonSystemTables,
			[Id],
			[Name],
			[Description]
		)
```