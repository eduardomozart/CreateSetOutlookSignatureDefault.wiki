The script supports granular control over who gets which signature within the [Signatures\{Signature}](https://github.com/eduardomozart/CreateSetOutlookSignatureDefault/tree/main/Signatures) folder:

* **Specific E-mail Account**: [glpi@contoso.com](https://github.com/eduardomozart/CreateSetOutlookSignatureDefault/blob/main/Signatures/Default/glpi%40contoso.com.htm).
* **Domain Specific**: [contoso.com.txt](https://github.com/eduardomozart/CreateSetOutlookSignatureDefault/blob/main/Signatures/Default/contoso.com.txt) or [fabrikam.com.txt](https://github.com/eduardomozart/CreateSetOutlookSignatureDefault/blob/main/Signatures/Default/fabrikam.com.txt) (TXT signature applies to anyone with that email domain).
* **Default**: 
  * [default.txt](https://github.com/eduardomozart/CreateSetOutlookSignatureDefault/blob/main/Signatures/Default/default.txt) (TXT signature applies if no specific e-mail account or domain TXT file is found).
  * [default.html](https://github.com/eduardomozart/CreateSetOutlookSignatureDefault/blob/main/Signatures/Default/default.htm): (HTML signature applies if no specific e-mail account or domain HTML file is found).

Note that the script detects the email address and domain based on the email accounts configured in the email client, not the user's email address in Active Directory (AD). For example, if the user's email address is ``cq@contoso.com`` in AD, but they have the email accounts ``cq@contoso.com`` and ``glpi@contoso.com`` configured in their email client:

* The email account ``cq@contoso.com`` will receive the TXT signature of [contoso.com.txt](https://github.com/eduardomozart/CreateSetOutlookSignatureDefault/blob/main/Signatures/Default/contoso.com.txt) and the HTML signature [default.html](https://github.com/eduardomozart/CreateSetOutlookSignatureDefault/blob/main/Signatures/Default/default.htm) (because the email account ``cq@contoso.com`` and the domain ``contoso.com`` do not have any custom HTML signature files).
* The email account ``glpi@contoso.com`` will receive the HTML signature from the file [glpi@contoso.com.htm](https://github.com/eduardomozart/CreateSetOutlookSignatureDefault/blob/main/Signatures/Default/glpi%40contoso.com.htm) (or ``glpi@contoso.com.html``) and the TXT signature from the domain [contoso.com.txt](https://github.com/eduardomozart/CreateSetOutlookSignatureDefault/blob/main/Signatures/Default/contoso.com.txt).

If no HTML file exists, the TXT file will be used to generate the HTML file. If neither the TXT nor the HTML file is found, the script does nothing.