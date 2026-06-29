**Creates a calculated table based on the INFO.VIEW.TABLES() function.**

**The documentation for the columns of the INFO.VIEW.TABLES() table is available at the following link:** https://learn.microsoft.com/en-us/dax/info-view-tables-function-dax 

**Code**
```DAX
SemanticModelTables = 
VAR SemanticModelTables = INFO.VIEW.TABLES()
RETURN
    SemanticModelTables
```