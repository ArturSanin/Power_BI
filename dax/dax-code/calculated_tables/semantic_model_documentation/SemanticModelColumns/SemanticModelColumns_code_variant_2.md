**Creates a calculated table based on the INFO.VIEW.COLUMNS() function.**

**The documentation for the columns of the INFO.VIEW.COLUMNS() table is available at the following link:** https://learn.microsoft.com/en-us/dax/info-view-columns-function-dax 

**Code**
```DAX
SemanticModelColumns = 
VAR SemanticModelColumns = INFO.VIEW.COLUMNS()
RETURN
	SemanticModelColumns
```