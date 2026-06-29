**Creates a calculated table based on the INFO.VIEW.MEASURES() function.**

**The documentation for the columns of the INFO.VIEW.MEASURES() table is available at the following link:** https://learn.microsoft.com/en-us/dax/info-view-measures-function-dax 

**Remark: The column INFO.VIEW.MEASURES()[DataType] is displayed in the table but is completely empty. The values can still be viewed using the DAX Query View.**

**Code**
```DAX
SemanticModelMeasures = 
VAR SemanticModelMeasures = INFO.VIEW.MEASURES()
RETURN
	SemanticModelMeasures
```