**This DAX query returns all system-generated tables in the semantic model based on the `SystemFlags` property returned by `INFO.TABLES()`.**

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
	// Select system-generated tables based on the SystemFlags property.
	VAR SystemTables = FILTER(
		InfoTables,
		[SystemFlags] > 0
	)
	RETURN
		SELECTCOLUMNS(
			SystemTables,
			[Id],
			[Name],
			[Description]
		)
```