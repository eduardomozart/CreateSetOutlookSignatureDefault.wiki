To deploy this script to run every time a user logs in, you can use a Group Policy Object (GPO).

## Step 1: Place Script on a Network Share

Copy the entire ``CreateSetOutlookSignatureDefault`` project folder (including ``CreateSetOutlookSignatureDefault.vbs``, ``signatures.csv``, and the ``Signatures\`` folder) to a network location that is accessible to all target users with read permissions. A common and recommended location is the ``NETLOGON`` share on a domain controller (e.g., ``\\YOUR_DOMAIN\NETLOGON\OutlookSignature``). You can do this from any administrative workstation on the domain without needing to log in directly to a domain controller or copying directly to the ``C:\Windows\SYSVOL\sysvol\<domain_name>\scripts`` folder. This method requires you to have an interactive session on the domain controller itself (e.g., via Remote Desktop, a console session, or PowerShell Remoting).

Only accounts with administrative privileges (like members of "Domain Admins" or "Group Policy Creator Owners") have the necessary permissions to write files to ``SYSVOL`` or ``NETLOGON``. This is a critical security feature that prevents unauthorized changes to logon scripts and policies.

## Step 2: Create and Configure the GPO

1. Open the **Group Policy Management** console (``gpmc.msc``) on a domain controller.
2. Navigate to the Organizational Unit (OU) that contains the user accounts you want to target.
3. Right-click the OU and select **Create a GPO in this domain, and Link it here...**.
4. Name the GPO something descriptive, like **Outlook Signature Deployment**, and click [OK].
5. Right-click the newly created GPO and select **Edit**.

## Step 3: Add the Logon Script

1. In the **Group Policy Management Editor**, navigate to: **User Configuration > Policies > Windows Settings > Scripts (Logon/Logoff)**
2. In the right pane, double-click on **Logon**.
3. Click the [**Add**] button.
4. In the **Script Name** field, enter the UNC path to the script on the network share (e.g., ``\\YOUR_DOMAIN\NETLOGON\CreateSetOutlookSignatureDefault\CreateSetOutlookSignatureDefault.vbs``).
5. In the **Script Parameters** field, you can add any of the arguments mentioned at [Command-line arguments](https://github.com/eduardomozart/CreateSetOutlookSignatureDefault/wiki/Command%E2%80%90line-arguments).
6. Click [**OK**], then [**Apply**], and [**OK**] again to close the **Logon Properties** window.

## Step 4: Verify Deployment

After the GPO has been linked, the script will run the next time a user from the target OU logs into their account. Have a user log off and log back on to confirm that their Outlook signature has been created or updated as expected.