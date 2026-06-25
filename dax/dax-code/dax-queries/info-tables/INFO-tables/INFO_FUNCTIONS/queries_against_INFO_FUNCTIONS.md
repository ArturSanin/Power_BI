**DAX queries against the table returned by the INFO.FUNCTIONS() function.**

**You can find the documentation for the columns of the INFO.FUNCTIONS() table at the following link:** https://learn.microsoft.com/en-us/dax/info-functions-function-dax

```DAX
// Selects all columns from the INFO.FUNCTIONS() table.
EVALUATE
	VAR InfoFunctions = SELECTCOLUMNS(
		INFO.FUNCTIONS(),
		"FunctionName", [FUNCTION_NAME],
		"Description", [DESCRIPTION],
		"ParameterList", [PARAMETER_LIST],
		"ReturnType", [RETURN_TYPE],
		"Origin", [ORIGIN],
		"InterfaceName", [INTERFACE_NAME],
		"LibraryName", [LIBRARY_NAME],
		"DLLName", [DLL_NAME],
		"HelpFile", [HELP_FILE],
		"HelpContext", [HELP_CONTEXT],
		"Object", [OBJECT],
		"Caption", [CAPTION],
		"ParameterInfo", [PARAMETERINFO],
		"DirectQueryPushable", [DIRECTQUERY_PUSHABLE],
		"VisualCalculationInfo", [VISUAL_CALCULATIONS_INFO]
	)
	RETURN
		InfoFunctions



// Total number of functions currently available in DAX.
EVALUATE
	VAR InfoFunctions = INFO.FUNCTIONS()
	VAR NumberOfFunctions = COUNTROWS(InfoFunctions)
	RETURN
		ROW(
			"Count", NumberOfFunctions
		)



// Current DAX function categories.
EVALUATE
	// Selects the INTERFACE_NAME column from the table returned by INFO.FUNCTIONS().
	VAR Categories = SELECTCOLUMNS(
		INFO.FUNCTIONS(),
		"FunctionCategories", [INTERFACE_NAME]
	)
	// Creates a table containing the distinct function categories.
	VAR DistinctCategories = DISTINCT(Categories)
	RETURN
		DistinctCategories
	ORDER BY [FunctionCategories] ASC



// Total number of DAX function categories.
EVALUATE
	 // Selects the INTERFACE_NAME column from the table returned by INFO.FUNCTIONS().
	VAR Categories = SELECTCOLUMNS(
		INFO.FUNCTIONS(),
		"FunctionCategories", [INTERFACE_NAME]
	)
	// Creates a table with distinct function categories.
	VAR DistinctCategories = DISTINCT(Categories)
	// Counts the number of distinct categories.
	VAR CategoryCount = COUNTROWS(DistinctCategories)
	RETURN
		ROW(
			"CategoryCount", CategoryCount
		)



// Total number of DAX functions by category.
EVALUATE
	VAR InfoFunctions = INFO.FUNCTIONS()
	// Selects the necessary columns.
	VAR SelectedColumns = SELECTCOLUMNS(
			InfoFunctions,
			"FunctionCategory", [INTERFACE_NAME]
		)
	// Grouping by function category and using the group by helpfing column 
	// to count the number of functions in the category. 
	VAR TblGroupBy = GROUPBY(
		SelectedColumns,
		[FunctionCategory],
		"FunctionCount",
		COUNTX(
			CURRENTGROUP(),
			1
		)
	)
	RETURN
		TblGroupBy
	ORDER BY [FunctionCount] DESC



// Filters all DAX functions in the DATETIME category.
EVALUATE
	VAR InfoFunctionsSelectedColumns = SELECTCOLUMNS(
		INFO.FUNCTIONS(),
		"FunctionName", [FUNCTION_NAME],
		"Description", [DESCRIPTION],
		"InterfaceName", [INTERFACE_NAME]
	)
	VAR DatetimeDAXFunctions = FILTER(
		InfoFunctionsSelectedColumns,
		[InterfaceName] = "DATETIME"
	)
	RETURN
		DatetimeDAXFunctions
	ORDER BY [FunctionName] ASC



// Filters all DAX functions in the ENGINEERING category.
EVALUATE
	VAR InfoFunctionsSelectedColumns = SELECTCOLUMNS(
		INFO.FUNCTIONS(),
		"FunctionName", [FUNCTION_NAME],
		"Description", [DESCRIPTION],
		"InterfaceName", [INTERFACE_NAME]
	)
	VAR EngineeringDAXFunctions = FILTER(
		InfoFunctionsSelectedColumns,
		[InterfaceName] = "ENGINEERING"
	)
	RETURN
		EngineeringDAXFunctions
	ORDER BY [FunctionName] ASC



// Filters all DAX functions in the FILTER category.
EVALUATE
	VAR InfoFunctionsSelectedColumns = SELECTCOLUMNS(
		INFO.FUNCTIONS(),
		"FunctionName", [FUNCTION_NAME],
		"Description", [DESCRIPTION],
		"InterfaceName", [INTERFACE_NAME]
	)
	VAR FilterDAXFunctions = FILTER(
		InfoFunctionsSelectedColumns,
		[InterfaceName] = "FILTER"
	)
	RETURN
		FilterDAXFunctions
	ORDER BY [FunctionName] ASC  



// Filters all DAX functions in the QUERY category.
EVALUATE
	VAR InfoFunctionsSelectedColumns = SELECTCOLUMNS(
		INFO.FUNCTIONS(),
		"FunctionName", [FUNCTION_NAME],
		"Description", [DESCRIPTION],
		"InterfaceName", [INTERFACE_NAME]
	)
	VAR QueryDAXFunctions = FILTER(
		InfoFunctionsSelectedColumns,
		[InterfaceName] = "QUERY"
	)
	RETURN
		QueryDAXFunctions
	ORDER BY [FunctionName] ASC



// DAX functions without a description in the table returned by INFO.FUNCTIONS().
EVALUATE
	VAR InfoFunctionsSelectedColumns = SELECTCOLUMNS(
		INFO.FUNCTIONS(),
		"FunctionName", [FUNCTION_NAME],
		"Description", [DESCRIPTION],
        "FunctionCategory", [INTERFACE_NAME]
	)
	VAR FilteredTable = FILTER(
		InfoFunctionsSelectedColumns,
		ISBLANK([Description]) || [Description] = ""
	)
	RETURN
		FilteredTable
	ORDER BY [FunctionName] ASC



// Number of DAX functions without a description in the table returned by INFO.FUNCTIONS().
EVALUATE
	VAR InfoFunctionsSelectedColumns = SELECTCOLUMNS(
		INFO.FUNCTIONS(),
		"FunctionName", [FUNCTION_NAME],
		"Description", [DESCRIPTION],
		"FunctionCategory", [INTERFACE_NAME]
	)
	VAR FilteredTable = FILTER(
		InfoFunctionsSelectedColumns,
		ISBLANK([Description]) || [Description] = ""
	)
	VAR WithoutDesctiptionCount = COUNTROWS(FilteredTable)
	RETURN
		ROW(
			"WithoutDesctiptionCount", WithoutDesctiptionCount
		)



// DAX functions with a description in the table returned by INFO.FUNCTIONS().
EVALUATE
	VAR InfoFunctionsSelectedColumns = SELECTCOLUMNS(
		INFO.FUNCTIONS(),
		"FunctionName", [FUNCTION_NAME],
		"Description", [DESCRIPTION],
		"FunctionCategory", [INTERFACE_NAME]
	)
	VAR FilteredTable = FILTER(
		InfoFunctionsSelectedColumns,
		NOT ISBLANK([Description]) && [Description] <> ""
	)
	RETURN
		FilteredTable
	ORDER BY [FunctionName] ASC



// Number of DAX functions with a description in the table returned by INFO.FUNCTIONS().
EVALUATE
	VAR InfoFunctionsSelectedColumns = SELECTCOLUMNS(
		INFO.FUNCTIONS(),
		"FunctionName", [FUNCTION_NAME],
		"Description", [DESCRIPTION],
		"FunctionCategory", [INTERFACE_NAME]
	)
	VAR FilteredTable = FILTER(
		InfoFunctionsSelectedColumns,
		NOT ISBLANK([Description]) && [Description] <> ""
	)
	VAR WithoutDesctiptionCount = COUNTROWS(FilteredTable)
	RETURN
		ROW(
			"WithoutDesctiptionCount", WithoutDesctiptionCount
		)