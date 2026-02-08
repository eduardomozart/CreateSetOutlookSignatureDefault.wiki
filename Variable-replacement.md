The script uses ``%%`` delimiters to identify variables to replace.

## User attributes (AD)

Standard Active Directory (AD) attributes are injected into the templates (similar to Exchange Online flow rule [tokens](https://learn.microsoft.com/en-us/exchange/security-and-compliance/mail-flow-rules/disclaimers-signatures-footers-or-headers)):

* ``%%sAMAccountName%%``: The user's login name.
* ``%%DisplayName%%``: The full name formatted as it appears in the [Global Address List (GAL)](https://en.wikipedia.org/wiki/Global_Address_List).
* ``%%FirstName%%``: Only the user's first name.
* ``%%Initials%%``: The initials of the user's name.
* ``%%LastName%%``: The user's last name (surname).
* ``%%Phone%%``: The main work phone number.
* ``%%HomePhone%%``: The user's home phone number.
* ``%%Pager%%``: The pager number (rarely used nowadays, but a legacy feature of Active Directory).
* ``%%MobilePhone%%``: The registered corporate or personal mobile phone number.
* ``%%Fax%%``: The user's business fax number.
* ``%%Email%%``: The user's email (e.g., ``user@domain.com``).
* ``%%StreetAddress%%``: The street address (street, number) of the business address.
* ``%%PostOfficeBox%%``: The post office box number, if there is one.
* ``%%City%%``: The name of the city where the user's business address is located.
* ``%%StateOrProvince%%``: The state or federative unit of the address.
* ``%%PostalCode%%``: The postal code (ZIP) of the business address.
* ``%%CountryOrRegion%%``: The country or geographic region associated with the address.
* ``%%Title%%``: The user's job title or position (e.g., Systems Analyst).
* ``%%Department%%``: The sector or department where the user works (e.g., IT, HR).
* ``%%Manager%%``: The name of the user's direct manager as defined in Active Directory.
* ``%%Office%%``: Identification of the physical workplace (e.g., Room 302, Building B).
* ``%%Company%%``: The name of the user's organization or company.
* ``%%Notes%%``: The user's notes.
* ``%%Photo%%``: The user's photo (Base64 URI).

### Values manipulation

You can update the value of **User variables** in the Template to apply regular expressions (RegEx) specified in the variable syntax, such as ``%%Phone(\D)%%``. Let's say the value of the telephoneNumber attribute for a user in Active Directory is ``+1 (555) 123-4567``. ``\D`` is a RegEx pattern that matches any character that is not a digit. This will remove unwanted characters by applying the provided regular expression and replacing matches with an empty string, while maintaining backward compatibility for variables without RegEx. The result of this operation is that it becomes ``15551234567``. This is the value that ultimately replaces ``%%Phone(\D)%%`` in the final signature.

## Date variables

The system handles date calculations dynamically, so the templates don't need manual updating every year.

### Year

* ``%%Year%%``: Replaced by the current year (e.g., 2024).
* ``%%Year+1%%``: Replaced by the next year (e.g., 2025).
* ``%%Weekday%% ``

### Weekday

This placeholder finds the date of the first specified weekday that occurs on or after a given ReferenceDate. It is used to dynamically calculate start/end dates for signatures, which is particularly useful for handling periods around holidays.

Syntax: 

```csv
%%Weekday(ReferenceDate,DayOfWeek,FormatString)%%
```

* **ReferenceDate**: The starting date for the search (e.g., ``#1/1/2027#``).
* **DayOfWeek**: A number representing the target day of the week, where ``1``=Sunday, ``2``=Monday, ``3``=Tuesday, and so on, up to ``7``=Saturday.
* **FormatString**: A regular expression replacement pattern that defines the final output format. It uses backreferences to the original date parts (``$1``=Month, ``$2``=Day, ``$3``=Year) to construct the new date string. If you omit a placeholder (e.g., using ``$2/$1`` instead of ``$2/$1/$3``), that part of the date will not be included in the output. To add a leading zero to the day or month, you can place a ``0`` directly before the placeholder (e.g., ``0$2``).

Example from the [Christmas](https://github.com/eduardomozart/CreateSetOutlookSignatureDefault/tree/main/Signatures/Christmas) Template:

* ``%%Weekday(#1/1/%%Year+1%%#,1,"0$2/0$1/$3")%%``: Used for the "recess until" date. It finds the first Sunday (``1``) on or after January 1st of the next year and formats the result as ``DD/MM/YYYY``.
* ``%%Weekday(#1/1/%%Year+1%%#,2,"0$2/0$1/$3")%%``: Used for the "resuming activities" date. It finds the first Monday (``2``) on or after January 1st, effectively identifying the first workday of the new year (e.g., if Jan 1 is a Friday, the return might be Monday Jan 4) and formats the result as ``DD/MM/YYYY``.