# Utilities .NET

## Introduction

TeamControlium Utilities.NET package provides Automation test engineers with a suite of utilities to assist in development of a Test Framework and/or tests.

### Detokenizer
Automated tests frequently need create and/or have access to dynamic data.   Instances may include date offsets (such as Yesterdays date, tomorrow's date) random passwords that meets the target applications password strength requirements etc.  Handrolling these takes time and is an added burden to the automation engineer.  Therefore, the Detokenizer provides the ability to embed tokens in strings that are resolved at runtime.

**Examples**<br>

_Todays date in required format_<br>
`string todaysDateInRequiredFormat = Detokenizer.ProcessTokensInString("Date today is: {date;today,MMMM dd, yyyy}");`<br>
Returns: "Date today is: March 01, 2018"  - If that was the day the code was executed.

_Day of the week_<br>
`string dayOfTheWeek = Detokenizer.ProcessTokensInString("Day today is: {date;today,dddd}");`<br>
Returns: "Day today is: Wednesday" - If run on a Wednesday

_Date 2 months ago in required format_<br>
`string dateTwoMonthsAgoInRequiredFormat = Detokenizer.ProcessTokensInString("Date 2 months ago was: {date;AddMonths(-2),MMMM dd, yyyy}");`<br>
Returns: "Date 2 months ago was: January 01, 2018"

_Random float between 1.5 and 2.5 to two decimal places_<br>
`string randomFloat = Detokenizer.ProcessTokensInString("{random;float(1.5,2.5);0.00}");`<br>
Example return: "1.78"

_Password with 8 characters, including 1 digit and no consecutive letters or digits_<br>
`string password = Detokenizer.ProcessTokensInString("{random;from(abcdefgh);1}");`<br>
`string password += Detokenizer.ProcessTokensInString("{random;from(jklmnop);1}");`<br>
`string password += Detokenizer.ProcessTokensInString("{random;from(rstuvwxyz);1}");`<br>
`string password += Detokenizer.ProcessTokensInString("{random;from(abcdefgh);1}");`<br>
`string password += Detokenizer.ProcessTokensInString("{random;from(jklmnop);1}");`<br>
`string password += Detokenizer.ProcessTokensInString("{random;from(rstuvwxyz);1}");`<br>
`string password += Detokenizer.ProcessTokensInString("{random;from(abcdefgh);1}");`<br>
`string password += Detokenizer.ProcessTokensInString("{random;digit;1}");`<br>
Example return: "hjugkua6"

_Nested tokens_<br>
`string fromNested = Detokenizer.ProcessTokensInString("{random;digits;{random;from(2345);1} }");`<br>
Would return a string containing 2, 3, 4 or 5 random digits.