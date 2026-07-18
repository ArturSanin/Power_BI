**Measure that greets the current user by extracting the first name from the user principal name (UPN). The measure assumes that the UPN follows the format FirstNameDelimiterLastName@Domain.**
- **If no domain is present, the full UPN is displayed.**
- **If a domain is present but the first and last names are not separated by the specified delimiter, the UPN without the domain is displayed.**
- **Otherwise, the first name is extracted and displayed in the greeting message.**

**Code**
```DAX
Greeting = 
// Define the initial text of the greeting message.
VAR GreetingPrefix = "😊 Welcome back, "
// Retrieve the user principal name of the current user.
VAR UPN = USERPRINCIPALNAME()
VAR LenUPN = LEN(UPN)
// User principal name without domain.
VAR UPNWithoutDomain = LEFT(
        UPN,
        SEARCH(
            "@",
            UPN,
            1,
            LenUPN + 1
        ) - 1
    )
VAR LenUPNWithoutDomain = LEN(UPNWithoutDomain)
// Enter the delimiter between the first and last name here.
VAR Delimiter = "."
// Extract the first name.
VAR UserFirstName = LEFT(
    UPNWithoutDomain,
    SEARCH(
        Delimiter,
        UPNWithoutDomain,
        1,
        LenUPNWithoutDomain + 1
    ) - 1
)
VAR LenUserFirstName = LEN(UserFirstName)
// Formatting the first name by capitalizing the first letter and converting the remaining letters to lowercase.
VAR UserFirstNameCapitalized = UPPER(LEFT(UserFirstName, 1)) & LOWER(RIGHT(UserFirstName, LEN(UserFirstName) - 1))
// The displayed name in the greeting message. 
VAR DisplayedName = IF(
    LenUPN = LenUPNWithoutDomain, UPN, // If there is no domain, display the whole user principal name.
    IF( 
        LenUPNWithoutDomain = LenUserFirstName, UPNWithoutDomain, // If there is no delimiter, display user principal name without domain.
        UserFirstNameCapitalized // Otherwise, display the formatted first name.
    )
)
// Combine the greeting text with the current user's displayed name.
VAR Greeting = GreetingPrefix & DisplayedName & "!"
RETURN
    Greeting
```