Welcome to the CreateSetOutlookSignatureDefault wiki!

## History

When I created this script, it was initially designed to configure email signatures for a small company. The goal was to automate the process of creating signatures for new hires as they logged in with their AD account on the company's AD domain. The company had two CNPJs (equivalent to the US EIN), so some AD users had two email accounts: one with the domain ``contoso.com`` and another with ``fabrikam.com`` (censored domain names).

Initially, the plan was to make the script public after completion in 2021, but due to the time required to anonymize it, this task wasn't accomplished. Fast-forward to 2026, and in a new company where I started working, we faced a similar issue: email signatures weren't automated and weren't standardized across all tools and users.

I initially sought a new solution based on more recent technologies like PowerShell, but our environment is diverse, with users on classic Outlook desktop and others on the New Outlook with an OWA (Outlook Web App) interface compatible with roaming signatures (Microsoft 365 and Outlook.com accounts).

I couldn't find a solution that met these requirements and supported Roaming Signatures synchronization, and most solutions I found online were behind a paywall. Recalling the original script, I decided to revive it, adding new functions, fixing bugs, and studying Roaming Signatures to update the script and make it compatible with the New Outlook (OWA). Future plans include migrating the script to a more modern language like PowerShell.

Interestingly, I recently reconnected with the company where I initially implemented the script and found it's still in use today to automate email signatures.