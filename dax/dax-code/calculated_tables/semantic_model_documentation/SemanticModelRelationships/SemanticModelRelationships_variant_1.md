**Creates a calculated table based on the INFO.VIEW.RELATIONSHIPS() function.**

**The documentation for the columns of the INFO.VIEW.RELATIONSHIPS() table is available at the following link:** https://learn.microsoft.com/en-us/dax/info-view-relationships-function-dax 

**Remark: The selection of INFO.VIEW.RELATIONSHIPS()[State] causes the error "An unexpected exception occurred". For this reason, the column has been excluded (commented out) in the code. The values can still be inspected using a DAX Query View query.**

```DAX 
SemanticModelRelationships = 
VAR SemanticModelRelationships = SELECTCOLUMNS(
		INFO.VIEW.RELATIONSHIPS(),
		"Id", [ID],
        "Name", [Name],
        "Relationship", [Relationship],
        "Model", [Model],
        "IsActive", [IsActive],
        "CrossFilteringBehavior", [CrossFilteringBehavior],
        "RelyOnReferentialIntegrity", [RelyOnReferentialIntegrity],
        "FromTable", [FromTable],
        "FromColumn", [FromColumn],
        "FromCardinality", [FromCardinality],
        "ToTable", [ToTable],
        "ToColumn", [ToColumn],
        "ToCardinality", [ToCardinality],
        // "State", [State],
        "SecurityFilteringBehavior", [SecurityFilteringBehavior]
	)
RETURN
    SemanticModelRelationships
```