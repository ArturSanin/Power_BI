**This DAX query returns the selected columns from the table returned by `INFO.TABLES()`, in the specified order and with the specified column names.**

**For a description of the columns returned by `INFO.TABLES()`, see the official Microsoft documentation: <https://learn.microsoft.com/en-us/dax/info-tables-function-dax>**

```DAX
EVALUATE
	// Select, reorder, and rename the required columns.
	VAR InfoTables = SELECTCOLUMNS(
		INFO.TABLES(),
		"Id", [ID],
		"ModelId", [ModelID],
		"Name", [Name],
		"DataCategory", [DataCategory],
		"Description", [Description],
		"IsHidden", [IsHidden],
		"TableStorageId", [TableStorageID],
		"ModifiedTime", [ModifiedTime],
		"StructureModifiedTime", [StructureModifiedTime],
		"SystemFlags", [SystemFlags],
		"ShowAsVariationsOnly", [ShowAsVariationsOnly],
		"IsPrivate", [IsPrivate],
		"DefaultDetailRowsDefinitionId", [DefaultDetailRowsDefinitionID],
		"AlternateSourcePrecedence", [AlternateSourcePrecedence],
		"RefreshPolicyId", [RefreshPolicyID],
		"CalculationGroupId", [CalculationGroupID],
		"ExcludeFromModelRefresh", [ExcludeFromModelRefresh],
		"LineageTag", [LineageTag],
		"SourceLineageTag", [SourceLineageTag],
		"SystemManaged", [SystemManaged],
		"ExcludeFromAutomaticAggregations", [ExcludeFromAutomaticAggregations]
	)
	RETURN
		InfoTables
```