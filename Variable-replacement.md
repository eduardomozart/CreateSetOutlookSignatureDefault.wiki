# Variable replacement

The script uses ``%%`` delimiters to identify variables to replace.

## User attributes (AD)

Standard Active Directory (AD) attributes are injected into the templates (similar to Exchange Online flow rule [tokens](https://learn.microsoft.com/en-us/exchange/security-and-compliance/mail-flow-rules/disclaimers-signatures-footers-or-headers)):

* ``%%sAMAccountName%%``: The user's login name.
* ``%%DisplayName%%``: The full name formatted as it appears in the [Global Address List (GAL)](https://en.wikipedia.org/wiki/Global_Address_List).
* ``%%FirstName%%``: Only the user's first name.
* ``%%Initials%%``: The initials of the user's name.
* ``%%LastName%%``: The user's last name (surname).
* ``%%Phone%%``: The main work phone number.
* ``%%OtherPhone%%``
* ``%%HomePhone%%``: The user's home phone number.
* ``%%OtherHomePhone%%``
* ``%%Pager%%``: The pager number (rarely used nowadays, but a legacy feature of Active Directory).
* ``%%MobilePhone%%``: The registered corporate or personal mobile phone number.
* ``%%Fax%%``: The user's business fax number.
* ``%%OtherFax%%``
* ``%%Email%%``: The user's email (e.g., ``user@domain.com``).
* ``%%StreetAddress%%``: The street address (street, number) of the business address.
* ``%%PostOfficeBox%%``: The post office box number, if there is one.
* ``%%City%%``: The name of the city where the user's business address is located.
* ``%%State%%``: The state or federative unit of the address.
* ``%%PostalCode%%``: The postal code (ZIP) of the business address.
* ``%%Country%%``: The country or geographic region associated with the address.
* ``%%CountryAbbreviation%%``
* ``%%Title%%``: The user's job title or position (e.g., Systems Analyst).
* ``%%Department%%``: The sector or department where the user works (e.g., IT, HR).
* ``%%Manager%%``: The name of the user's direct manager as defined in Active Directory.
* ``%%Office%%``: Identification of the physical workplace (e.g., Room 302, Building B).
* ``%%Company%%``: The name of the user's organization or company.
