**Creates a calculated table containing a consolidated overview of semantic model objects from INFO.VIEW.COLUMNS, INFO.VIEW.MEASURES, INFO.VIEW.RELATIONSHIPS, and INFO.VIEW.TABLES.**

**Code**
```DAX
SemanticModelObjects = 
VAR SemanticModelColumnObjects = SELECTCOLUMNS(
    INFO.VIEW.COLUMNS(),
    "ObjectType", "Column",
    "ObjectId", [ID],
    "ObjectName", [Name],
    "ObjectDescription", [Description],
    "ObjectExpression", [Expression],
    "ObjectIsHidden", [IsHidden],
    "ObjectLineageTag", [LineageTag]
)
VAR SemanticModelMeasureObjects = SELECTCOLUMNS(
    INFO.VIEW.MEASURES(),
    "ObjectType", "Measure",
    "ObjectId", [ID],
    "ObjectName", [Name],
    "ObjectDescription", [Description],
    "ObjectExpression", [Expression],
    "ObjectIsHidden", [IsHidden],
    "ObjectLineageTag", [LineageTag]
)
VAR SemanticModelRelationshipsObjects = SELECTCOLUMNS(
    INFO.VIEW.RELATIONSHIPS(),
    "ObjectType", "Relationship",
    "ObjectId", [ID],
    "ObjectName", [Name],
    "ObjectDescription", BLANK(),
    "ObjectExpression", BLANK(),
    "ObjectIsHidden", BLANK(),
    "ObjectLineageTag", BLANK()
)
VAR SemanticModelTableObjects = SELECTCOLUMNS(
    INFO.VIEW.TABLES(),
    "ObjectType", "Table",
    "ObjectId", [ID],
    "ObjectName", [Name],
    "ObjectDescription", [Description],
    "ObjectExpression", [Expression],
    "ObjectIsHidden", [IsHidden],
    "ObjectLineageTag", [LineageTag]
)
// Union of all results into a single table.
VAR SemanticModelObjects = UNION(
    SemanticModelTableObjects,
    SemanticModelColumnObjects,
    SemanticModelMeasureObjects,
    SemanticModelRelationshipsObjects
)
RETURN  
    SemanticModelObjects
```