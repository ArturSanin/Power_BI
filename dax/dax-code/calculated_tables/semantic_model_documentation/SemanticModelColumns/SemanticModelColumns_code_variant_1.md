**Creates a calculated table based on the INFO.VIEW.COLUMNS() function.**

**The documentation for the columns of the INFO.VIEW.COLUMNS() table is available at the following link:** https://learn.microsoft.com/en-us/dax/info-view-columns-function-dax 

**Code**
```DAX
SemanticModelColumns = 
VAR SemanticModelColumns = SELECTCOLUMNS(
		INFO.VIEW.COLUMNS(),
		"Id", [ID],
		"Name", [Name],
		"Table", [Table],
		"DataType", [DataType],
		"DataCategory", [DataCategory],
		"Description", [Description],
		"IsHidden", [IsHidden],
		"IsUnique", [IsUnique],
		"IsKey", [IsKey],
		"IsNullable", [IsNullable],
		"Alignment", [Alignment],
		"SummarizeBy", [SummarizeBy],
		"ColumnStorage", [ColumnStorage],
		"Type", [Type],
		"SourceColumn", [SourceColumn],
		"Expression", [Expression],
		"FormatString", [FormatString],
		"IsAvailableInMDX", [IsAvailableInMDX],
		"SortByColumn", [SortByColumn],
		"GroupingBehavior", [GroupingBehavior],
		"SourceProviderType", [SourceProviderType],
		"DisplayFolder", [DisplayFolder],
		"AlternateOf", [AlternateOf],
		"LineageTag", [LineageTag]
	)
RETURN  
    SemanticModelColumns
```