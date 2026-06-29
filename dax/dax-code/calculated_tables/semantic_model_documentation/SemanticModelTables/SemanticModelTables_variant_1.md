**Creates a calculated table based on the INFO.VIEW.TABLES() function.**

**The documentation for the columns of the INFO.VIEW.TABLES() table is available at the following link:** https://learn.microsoft.com/en-us/dax/info-view-tables-function-dax 

**Code**
```DAX
SemanticModelTables = 
VAR SemanticModelTables = SELECTCOLUMNS(
		INFO.VIEW.TABLES(),
		"Id", [ID],
        "Name", [Name],
        "Model", [Model],
        "DataCategory", [DataCategory],
        "Description", [Description],
		"IsHidden", [IsHidden],
		"StorageMode", [StorageMode],
		"TableStorage", [TableStorage],
		"Expression", [Expression],
		"ShowAsVariationOnly", [ShowAsVariationOnly],
        "IsPrivate", [IsPrivate],
        "CalculationGroupPrecedence", [CalculationGroupPrecedence],
		"LineageTag", [LineageTag]
	)
RETURN
    SemanticModelTables
```