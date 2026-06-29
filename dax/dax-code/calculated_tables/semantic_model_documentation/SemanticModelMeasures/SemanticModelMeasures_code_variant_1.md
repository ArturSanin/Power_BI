**Creates a calculated table based on the INFO.VIEW.MEASURES() function.**

**The documentation for the columns of the INFO.VIEW.MEASURES() table is available at the following link:** https://learn.microsoft.com/en-us/dax/info-view-measures-function-dax 

**Remark: The selection of INFO.VIEW.MEASURES()[DataType] causes the error "An unexpected exception occurred". For this reason, the column has been excluded (commented out) in the code. The values can still be inspected using a DAX Query View query.**

**Code**
```DAX
SemanticModelMeasures = 
VAR SemanticModelMeasures = SELECTCOLUMNS(
		INFO.VIEW.MEASURES(),
		"Id", [ID],
		"Name", [Name],
		"Table", [Table],
		"Description", [Description],
		// "DataType", [DataType],
		"Expression", [Expression],
		"FormatString", [FormatString],
		"IsHidden", [IsHidden],
		"State", [State],
		"KPIID", [KPIID],
		"IsSimpleMeasure", [IsSimpleMeasure],
		"DisplayFolder", [DisplayFolder],
		"DetailRowsDefinition", [DetailRowsDefinition],
		"DataCategory", [DataCategory],
		"FormatStringDefinition", [FormatStringDefinition],
		"LineageTag", [LineageTag]
	)
RETURN
    SemanticModelMeasures
```