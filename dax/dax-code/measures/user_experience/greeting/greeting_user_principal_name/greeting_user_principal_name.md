**Measure that greets the current user using their user principal name.**

**Code**
```DAX
Greeting = 
// Define the initial text of the greeting message.
VAR GreetingPrefix = "😊 Welcome back, "
// Retrieve the user principal name of the current user.
VAR UPN = USERPRINCIPALNAME()
// Combine the greeting text with the current user's identifier.
VAR Greeting = GreetingPrefix & UPN & "!"
RETURN
    Greeting
```