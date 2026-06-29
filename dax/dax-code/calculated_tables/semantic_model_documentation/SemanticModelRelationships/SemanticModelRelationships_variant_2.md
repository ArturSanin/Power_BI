**Creates a calculated table based on the INFO.VIEW.RELATIONSHIPS() function.**

**The documentation for the columns of the INFO.VIEW.RELATIONSHIPS() table is available at the following link:** https://learn.microsoft.com/en-us/dax/info-view-relationships-function-dax 

**Remark: The column INFO.VIEW.RELATIONSHIPS()[State] is displayed in the table but is completely empty. The values can still be viewed using the DAX Query View.**

**Code**
```DAX 
SemanticModelRelationships = 
VAR SemanticModelRelationships = INFO.VIEW.RELATIONSHIPS()
RETURN
    SemanticModelRelationships
```