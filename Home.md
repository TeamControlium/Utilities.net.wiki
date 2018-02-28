# Utilities .NET

## Introduction

TeamControlium Utilities.NET package provides Automation test engineers with a suite of utilities to assist in development of a Test Framework and/or tests.

### Detokenizer
Automated tests frequently need create and/or have access to dynamic data.   Instances may include date offsets (such as Yesterdays date, tomorrow's date) random passwords that meets the target applications password strength requirements etc.  Handrolling these takes time and is an added burden to the automation engineer.  Therefore, the Detokenizer provides the ability to embed tokens in strings that are resolved at runtime.

**Examples**
_Todays date in required format_
string todaysDateInRequiredFormat = Detokenizer.ProcessTokensInString("Date today is: {date;today,MMMM dd, yyyy}");
Returns: "Date today is: March 01, 2018"  - If that was the day the code was executed.



