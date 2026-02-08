The script supports the following command-line arguments:

- **(No arguments)**: By default, the script runs in a mode that forces the update of the user's Outlook signature. While complete prevention isn't feasible, any manual changes the user has made to their signature file will be overwritten, reapplying the standard signatures.
- ``/noforce``: This argument prevents the script from forcefully overwriting an existing signature. When this is used, the script will only update the signature if the template on the server is newer than the user's local copy or if the user's information in Active Directory has changed. This allows users to customize their signatures and retain their changes.
- ``/verbose``: Enables detailed output logging for monitoring the script's execution.
- ``/debug``: Enables even more detailed logging, including debug messages, for troubleshooting purposes.
- ``/log``: Enable debug logging to a file (``%TEMP%\CreateSetOutlookSignature.log``).

To run the script manually, you can execute it from the Command Prompt or PowerShell. Using ``cscript.exe`` is recommended to see any output messages directly in the console window. You can also include any of the supported command-line arguments. For example, to run it in verbose mode, use:

```
%windir%\system32\cscript.exe CreateSetOutlookSignature.vbs /verbose
```

