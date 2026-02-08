The [signature.csv](https://github.com/eduardomozart/CreateSetOutlookSignatureDefault/blob/main/signatures.csv) file is a rule engine that defines when a specific signature theme should be active (e.g., a standard signature vs. a Christmas/Holiday signature). The script handles date calculations dynamically, so the templates don't need manual updating every year.

The order of the rules is important: the rules are applied from top to bottom. A signature will be created for each matching rule, and the default signature will be set to the last matching rule.

Syntax: 

```csv
StartDate;EndDate;SignatureFolder;EmailRegex
```

**Row 1**

```csv
%%Month%%/%%Day%%/%%Year%%;%%Month%%/%%Day%%/%%Year%%;Default;([a-z0-9!#$%&'*+/=?^_`{|}~-]+(?:\.[a-z0-9!#$%&'*+/=?^_`{|}~-]+)*@(?:[a-z0-9](?:[a-z0-9-]*[a-z0-9])?\.)+[a-z0-9](?:[a-z0-9-]*[a-z0-9])?)
```

This sets the "Default" signature. By using the current Month/Day/Year for both start and end, it likely acts as a fallback that is always valid for "today" if no other specific range is met. This is a standard email regex, ensuring the rule applies to valid email addresses, but you can adapt it to match specific email addresses or domains.

**Row 2 (Christmas)**

```csv
%%Weekday(#12/1/%%Year%%#,1,"$1/$2/$3")%%;%%Weekday(#1/1/%%Year+1%%#,1,"$1/$2/$3")%%;Christmas;([a-z0-9!#$%&'*+/=?^_`{|}~-]+(?:\.[a-z0-9!#$%&'*+/=?^_`{|}~-]+)*@(?:[a-z0-9](?:[a-z0-9-]*[a-z0-9])?\.)+[a-z0-9](?:[a-z0-9-]*[a-z0-9])?)
```

This defines the Christmas recess period. Starting on December 1st, the signatures will be changed to the "Christmas" theme, which features a custom Christmas image and adds a message to the footer informing about the Christmas period, which runs from December 24th to January 1st.

* **StartDate**: Approximately December 1st of the current year (``%%Year%%``).
* **EndDate**: Approximately January 1st of the next year (``%%Year+1%%``).
* **SignatureFolder**: ``Christmas``. This tells the script to look in the [Signatures\Christmas](https://github.com/eduardomozart/CreateSetOutlookSignatureDefault/tree/main/Signatures/Christmas) folder for templates.
* **EmailRegex**: This is a standard email regex, ensuring the rule applies to valid email addresses, but you can adapt it to match specific email addresses or domains.

How it works together:

1. The script runs.
2. It checks [signature.csv](https://github.com/eduardomozart/CreateSetOutlookSignatureDefault/blob/main/signatures.csv). If today is Dec 15th, it matches the "Christmas" row.
3. It goes to [Signatures\Christmas](https://github.com/eduardomozart/CreateSetOutlookSignatureDefault/tree/main/Signatures/Christmas).
4. For user ``alice@contoso.com``, it loads [contoso.com.txt](https://github.com/eduardomozart/CreateSetOutlookSignatureDefault/blob/main/Christmas/contoso.com.txt) and [default.htm](https://github.com/eduardomozart/CreateSetOutlookSignatureDefault/blob/main/Christmas/default.htm) signature files.
5. It replaces ``%%Year%%`` by the current year (e.g., 2024).
6. It calculates the return date using the ``%%Weekday(...)%%`` function (e.g., Jan 2nd, 2025).
7. The final signature includes the text: ``Announcement: We will be closed from 12/24/2024 to 01/02/2025...``

Refer to [Date variables](https://github.com/eduardomozart/CreateSetOutlookSignatureDefault/wiki/Variable-replacement/#date-variables) for more information.
