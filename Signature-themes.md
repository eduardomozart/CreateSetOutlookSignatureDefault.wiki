The [signature.csv](https://github.com/eduardomozart/CreateSetOutlookSignatureDefault/blob/main/signatures.csv) file is a rule engine that defines when a specific signature theme should be active (e.g., a standard signature vs. a Christmas/Holiday signature). The system handles date calculations dynamically, so the templates don't need manual updating every year.

The format is: 

```csv
StartDate;EndDate;SignatureFolder;EmailRegex
```

**Row 1**:

```csv
%%Month%%/%%Day%%/%%Year%%;%%Month%%/%%Day%%/%%Year%%;Default;([a-z0-9!#$%&'*+/=?^_`{|}~-]+(?:\.[a-z0-9!#$%&'*+/=?^_`{|}~-]+)*@(?:[a-z0-9](?:[a-z0-9-]*[a-z0-9])?\.)+[a-z0-9](?:[a-z0-9-]*[a-z0-9])?)
```

This sets the "Default" signature. By using the current Month/Day/Year for both start and end, it likely acts as a fallback that is always valid for "today" if no other specific range is met. This is a standard email regex, ensuring the rule applies to valid email addresses, but you can adapt it to match specific email addresses or domains.

**Row 2 (Christmas)**:

```csv
%%Weekday(#12/1/%%Year%%#,1,"$1/$2/$3")%%;%%Weekday(#1/1/%%Year+1%%#,1,"$1/$2/$3")%%;Christmas;([a-z0-9!#$%&'*+/=?^_`{|}~-]+(?:\.[a-z0-9!#$%&'*+/=?^_`{|}~-]+)*@(?:[a-z0-9](?:[a-z0-9-]*[a-z0-9])?\.)+[a-z0-9](?:[a-z0-9-]*[a-z0-9])?)
```

This defines the "Christmas" period.

* **StartDate**: Approximately December 1st of the current year (``%%Year%%``).
* **EndDate**: Approximately January 1st of the next year (``%%Year+1%%``).
* **SignatureFolder**: ``Christmas``. This tells the script to look in the ``Signatures\Christmas`` folder for templates.
* **EmailRegex**: This is a standard email regex, ensuring the rule applies to valid email addresses, but you can adapt it to match specific email addresses or domains.

Refer to [Date variables](https://github.com/eduardomozart/CreateSetOutlookSignatureDefault/wiki/Variable-replacement/#date-variables) for more information.
