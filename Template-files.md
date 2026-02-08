The script supports granular control over who gets which signature within the [Signatures](https://github.com/eduardomozart/CreateSetOutlookSignatureDefault/tree/main/Signatures) folder:

The script is designed to look for signature templates in a specific order of priority:

* **Specific E-mail Account**: A template for the user's full email address (e.g., ``glpi@contoso.com``).
* **Domain Specific**: A template that applies to anyone with that email domain (e.g., ``contoso.com.htm``).
* **Default**: A generic ``default.htm`` template that applies if no specific e-mail account or domain file is found.

Note that the script detects the email address and domain based on the email accounts configured in the email client, not the user's email address in Active Directory (AD). For example, if the user's email address is ``cq@contoso.com`` in AD, but they have the email accounts ``cq@contoso.com`` and ``glpi@contoso.com`` configured in their email client:

* The email account ``cq@contoso.com`` will receive the TXT signature of [contoso.com.txt](https://github.com/eduardomozart/CreateSetOutlookSignatureDefault/blob/main/Signatures/Default/contoso.com.txt) and the HTML signature [default.html](https://github.com/eduardomozart/CreateSetOutlookSignatureDefault/blob/main/Signatures/Default/default.htm) (because the email account ``cq@contoso.com`` and the domain ``contoso.com`` do not have any custom HTML signature files).
* The email account ``glpi@contoso.com`` will receive the HTML signature from the file [glpi@contoso.com.htm](https://github.com/eduardomozart/CreateSetOutlookSignatureDefault/blob/main/Signatures/Default/glpi%40contoso.com.htm) (or ``glpi@contoso.com.html``) and the TXT signature from the domain [contoso.com.txt](https://github.com/eduardomozart/CreateSetOutlookSignatureDefault/blob/main/Signatures/Default/contoso.com.txt).

If no HTML file exists, the TXT file will be used to generate the HTML file. If neither the TXT nor the HTML file is found, or if an email client is not installed or does not have a profile or email accounts configured, the script will do nothing.