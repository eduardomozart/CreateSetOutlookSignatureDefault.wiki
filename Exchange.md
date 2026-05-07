> [!IMPORTANT]
> ‼️ ‼️ ‼️ 
> 
> This is a WIP feature!
> 
> ‼️ ‼️ ‼️

Exchange offers two ways to set up signatures for mailboxes:

1. ``Set-MailboxMessageConfiguration`` PowerShell cmdlet.
2. Roaming Signatures.

This script will implement **local registration** (Outlook Classic) + **deferred roaming** (``Set-MailboxMessageConfiguration`` cmdlet for the new Outlook), because manual editing of Roaming Signatures is only possible within the client; direct script automation is not possible. There is no API or cmdlet to manipulate this new storage as late of 2025. Most enterprise solutions (CodeTwo, Exclaimer and Set-OutlookSignatures) seem to rely on custom Exchange Online Add-ins to set up signatures after an email is sent.

## ``Set-MailboxMessageConfiguration`` PowerShell cmdlet

> [!TIP]
> You can automate signatures through PowerShell by using the [AutomateSignatureInOutlook](https://o365reports.com/automate-email-signature-setup-in-outlook-using-powershell/) PowerShell script.

The [Set-MailboxMessageConfiguration](https://learn.microsoft.com/en-us/powershell/module/exchangepowershell/set-mailboxmessageconfiguration?view=exchange-ps) PowerShell cmdlet is used to configure Outlook on the web (OWA) settings for a specific mailbox in on-premises Exchange and the cloud-based service (Exchange Online).

```powershell
Connect-ExchangeOnline
Set-MailboxMessageConfiguration -Identity "user@contoso.com" -SignatureHTML $HTMLSignature -AutoAddSignature $true -AutoAddSignatureOnMobile $true -AutoAddSignatureOnReply $true
```

> [!WARNING]
> The ``SignatureHTML`` parameter does not support Base64 and ``file://`` URIs for ``img`` tags; images need to be hosted somewhere online so recipients can see them. Corporate domain is ideal for avoiding blocks. Alternatives: Azure Blob, AWS S3, or a trusted CDN with public CORS.

The account used must have the appropriate permissions to run the ``Set-MailboxMessageConfiguration`` cmdlet within your Exchange organization.

Once connected, you can set the HTML signature to be automatically added to new messages and replies for a user's mailbox. The ``Set-MailboxMessageConfiguration`` updates the signature in the cloud (OWA), which is then pulled by Outlook on the web/OWA and the new Outlook client, as the new app does not use the local ``%AppData%\Microsoft\Signatures`` for signatures.

The ``Set-MailboxMessageConfiguration`` PowerShell cmdlet does not directly work for setting signatures in the classic desktop Outlook for Windows (which uses local settings), Outlook for Mac, iOS, or Android as of late 2025. The ``Set-mailboxMessageConfiguration`` cmdlet parameters ending with ``OnMobile`` refer to the mobile interface of Outlook Web, which is rarely used these days. They do not refer to Outlook on Android or iOS. The mobile apps use their own, locally stored signature settings.

If the signature doesn't appear after running the command, verify the user's OWA signature settings directly or check the command's success using:

```powershell
Get-MailboxMessageConfiguration -Identity "user@contoso.com"
```

<img width="565" height="154" alt="image" src="https://github.com/user-attachments/assets/47bd32ec-e27d-4350-b795-e99ac9bf1ce2" />

Updates made to email signatures using the ``Set-MailboxMessageConfiguration`` PowerShell cmdlet generally take between 30 minutes to 24 hours to synchronize and appear in the new Outlook for Windows. You may also need to restart the Outlook application to trigger the synchronization.

> [!NOTE]
> The ``SignatureHTML`` parameter doesn't work if the Outlook Roaming Signatures feature is enabled in your cloud-based organization.

Admins can temporarily disable Roaming Signatures by setting the [PostponeRoamingSignaturesUntilLater](https://github.com/eduardomozart/CreateSetOutlookSignatureDefault/wiki/Exchange#exchange-online) parameter in the ``Set-OrganizationConfig`` cmdlet.

## Roaming Signatures

In newer versions of Outlook 365, Microsoft moved signature settings from the Windows Registry to the cloud (your Exchange mailbox). This allows signatures to sync across devices, but it effectively "breaks" the old method of deploying signatures via Registry keys (Reg_SZ) or GPO.

The Outlook roaming email signature feature enables users with a Microsoft 365 or Outlook.com account to sync their Outlook signature across their different devices. In newer versions of Outlook for Windows (2302+) and OWA, Microsoft moved signature settings from the Windows Registry to the Exchange Online mailbox as their internal signature repository. For instance, when you create your own Outlook signature on your Office PC 1, this signature will also be available in Outlook on your Office PC 2, if you have one. Outlook Roaming Signatures (syncing signatures across devices) are currently supported in Outlook Classic (Windows), Outlook Web (OWA), and the New Outlook (which only supports Outlook on Windows), but not natively on Outlook for Mac, Android, or iOS mobile devices as of late 2025.

### Requirements

Roaming Signatures (cloud signatures) are a feature exclusive to Outlook for Microsoft 365. They are not available in perpetual license versions, such as Outlook 2016, 2019, or 2021.

> [!NOTE]
> If a client is hosting their own Exchange Server, the feature will not be applicable.

For Outlook Classic, the minimum version and build requirements are:

* Current Channel: Version 2210 (Build 15726.20202) or higher.
* Monthly Enterprise Channel: Version 2303 (Build 16227.20212) or higher.
* Semi-Annual Enterprise Channel: Version 2302 or higher.

### Reverse engineering of Roaming Signatures (Outlook Classic)

The internals of Roaming Signatures in Outlook Classic do not seem to be disclosed anywhere, so I decided to take a look and reverse engineer its mechanism.

> [!WARNING]
> Please note that this is a personal study on the subject and may be incorrect or subject to change in future versions of Outlook Classic, and may only be applicable to Outlook Classic.

In the Outlook desktop (Classic) client, local and roaming signatures are located in ``%AppData%\Microsoft\Signatures`` and the settings are referenced in the registry. Therefore, a logon script can retrieve user data (name, position, extension, etc.), assemble the HTML signature, copy the files to ``%AppData%\Microsoft\Signatures`` and record the keys in the registry - fully automatable. To ensure synchronization and proper association with the user's account in Roaming Signatures, filenames should follow: ``Default (user@contoso.com)``, where ``Default`` is the signature name and ``user@contoso.com`` is the Outlook email account address.

With Outlook Classic, saving the signature in the ``%AppData%\Microsoft\Signatures`` folder (even with the nomenclature of Roaming Signature) does not automatically create a new Roaming Signature in Exchange Online, and manually updating the ``.htm`` file of an existing Roaming Signature does not sync it with the Exchange Online signature.

Here's a minimal PowerShell concept that allows you to manually update the ``.htm`` file and trigger an update on an existing Roaming Signature in Outlook Classic (Version 2601) with Exchange Online:

```powershell
# 1. Define your User and Signature Name
$UserEmail = "user@virtueyes.com.br"
$NewSigName = "Default" # Must match the filename in %AppData%\Microsoft\Signatures

# 2. Define Registry Path
$RegPath = "HKCU:\Software\Microsoft\Office\Outlook\Settings\Data"

# 3. Get the current JSON Blob
try {
    $JsonRaw = Get-ItemProperty -Path $RegPath -Name "${UserEmail}_roaming_signature_list" -ErrorAction Stop
} catch {
    Write-Warning "Registry key not found. Outlook may not have synced roaming settings yet."
    Exit
}

$JsonString = $JsonRaw."${UserEmail}_roaming_signature_list"

# 4. Manipulate the JSON string (String replacement is safer here than parsing objects due to complex escaping)
# A. Set Status to PENDINGSYNC
if ($JsonString -match '"status":"SYNCEDTOSERVICE"') {
    $JsonString = $JsonString -replace '"status":"SYNCEDTOSERVICE"', '"status":"PENDINGSYNC"'
    Write-Host "Status flipped to PENDINGSYNC." -ForegroundColor Green
} elseif ($JsonString -match '"status":"PENDINGSYNC"') {
    Write-Host "Status is already PENDINGSYNC." -ForegroundColor Yellow
}

# B. Add Signature Name to the list if missing
# Pattern: "value":"Sig1,Sig2"
if ($JsonString -match '"value":"(.*?)"') {
    $CurrentList = $matches[1]
    if ($CurrentList -notlike "*$NewSigName*") {
        # Append new signature
        $NewList = "$CurrentList,$NewSigName"
        # Handle case where list was empty or "null"
        if ($CurrentList -eq "" -or $CurrentList -eq "null") { $NewList = $NewSigName }
        
        $JsonString = $JsonString -replace '"value":".*?"', "`"value`":`"$NewList`""
        Write-Host "Added '$NewSigName' to the signature list." -ForegroundColor Green
    } else {
        Write-Host "Signature '$NewSigName' is already in the list." -ForegroundColor Yellow
    }
}

# 5. Write back to Registry
Set-ItemProperty -Path $RegPath -Name "${UserEmail}_roaming_signature_list" -Value $JsonString

#########################################

# Update the LastChangeVer value to force Outlook to sync with the cloud and apply the new signature settings.

# 6. Define the Profile Path (it's a well-known value; you don't need to change this)
$ProfilePath = "HKCU:\Software\Microsoft\Office\16.0\Outlook\Profiles\Outlook\9375CFF0413111d3B88A00104B2A6676"
$Name = "LastChangeVer"

# 7. Increase "LastChangeVer" value by 1
try {
    # Read the current binary data
    $CurrentBytes = (Get-ItemProperty -Path $ProfilePath -Name $Name -ErrorAction Stop).$Name
    
    # Convert bytes to an Integer (Int64)
    # The registry stores it as Little Endian, which BitConverter handles automatically on Windows
    $CurrentInt = [BitConverter]::ToInt64($CurrentBytes, 0)
    
    Write-Host "Current Version: $CurrentInt (Hex: $([BitConverter]::ToString($CurrentBytes)))" -ForegroundColor Yellow

    # Increment by 1
    $NewInt = $CurrentInt + 1
    
    # Convert back to Bytes
    $NewBytes = [BitConverter]::GetBytes([long]$NewInt)

    # Write back to Registry
    Set-ItemProperty -Path $ProfilePath -Name $Name -Value $NewBytes
    
    Write-Host "New Version:     $NewInt (Hex: $([BitConverter]::ToString($NewBytes)))" -ForegroundColor Green

} catch {
    Write-Error "Could not find the registry key. Please verify the profile GUID path."
}

#########################################

$Path = "HKCU:\Software\Microsoft\Office\16.0\Common\Roaming"
$Now = [DateTime]::UtcNow

# Function to convert Data into a Byte Array (SYSTEMTIME Structure)
function Get-SystemTimeBytes($Date) {
    $Year = [BitConverter]::GetBytes([int16]$Date.Year)
    $Month = [BitConverter]::GetBytes([int16]$Date.Month)
    $DayOfWeek = [BitConverter]::GetBytes([int16]$Date.DayOfWeek)
    $Day = [BitConverter]::GetBytes([int16]$Date.Day)
    $Hour = [BitConverter]::GetBytes([int16]$Date.Hour)
    $Minute = [BitConverter]::GetBytes([int16]$Date.Minute)
    $Second = [BitConverter]::GetBytes([int16]$Date.Second)
    $Millis = [BitConverter]::GetBytes([int16]$Date.Millisecond)

    # The exact order of the SYSTEMTIME Structure in Windows
    return $Year + $Month + $DayOfWeek + $Day + $Hour + $Minute + $Second + $Millis
}

$Bytes = Get-SystemTimeBytes $Now

# 8. Update the values in the registry
# Set-ItemProperty -Path $Path -Name "RoamingLastSyncTimeOutlook" -Value $Bytes
Set-ItemProperty -Path $Path -Name "RoamingLastWriteTimeOutlook" -Value $Bytes

Write-Host "Values updated to: $Now (UTC)" -ForegroundColor Green

Write-Host "Registry updated. Restart Outlook to trigger Cloud Sync." -ForegroundColor Cyan
```

You can run the script with the following command in Windows Powershell (no admin privileges are needed):

```
powershell -ExecutionPolicy Bypass -File UpdateRoamingSignature.ps1
```

1. Please update the first two lines of the PowerShell script accordingly to match your email account and signature name.

2. The ``HKEY_CURRENT_USER\Software\Microsoft\Office\Outlook\Settings`` registry key (specifically under ``\Data``) stores cached cloud settings for Outlook, which synchronize across devices, including preferences like pinning, signature settings, and signature roaming. You can check if the account is a Microsoft 365/Outlook.com one if it has subkeys corresponding to their email account in Outlook Classic. This key is used and created only by Outlook Classic (it does not apply to New Outlook).

3. It parses the ``user@contoso.com_roaming_signature_list`` REG_SZ value, which contains a JSON structure similar to:

```json
{"name":"roaming_signature_list","itemClass":"RoamingSetting","id":"RgAAAABDtyTS8ET2RbSxKe90JlSVBwDza9OqCq8tTqn6wagOqYSLAAAAAIAlAADza9OqCq8tTqn6wagOqYSLAAABRkqVAAAA0","scope":"user@contoso.com","parentSetting":"","secondaryKey":"","status":"SYNCEDTOSERVICE","type":"BlobArray","timestamp":0,"metadata":"","value":"Default,Test","isFirstSync":"false","source":"UserOverride"}
```

Note that, in the above example, we have two signatures defined on the cloud in the ``value`` field: "Default" and "Test".

4. The script takes two approaches:

- 4A) Update the ``status`` field to ``PENDINGSYNC`` to indicate that a change has been made on Outlook Classic and this change should be synced with Exchange Online.

- 4B) Add the signature name ``Default`` to the Roaming Signature list if it's not there yet (untested).

5. Applies the changes to the ``user@contoso.com_roaming_signature_list`` value in the registry.

6. Define the Profile Path (it's a well-known value; you don't need to change this) to ``HKCU:\Software\Microsoft\Office\16.0\Outlook\Profiles\Outlook\9375CFF0413111d3B88A00104B2A6676``.

7. Every time you change a roaming setting in Outlook, Outlook increases the ``LastChangeVer`` REG_SZ value in the registry.

8. The Office suite seems to use a REG_BINARY value ``RoamingLastWriteTimeOutlook`` at ``HKEY_CURRENT_USER\Software\Microsoft\Office\16.0\Common\Roaming`` to indicate the last time a change has been made on Outlook. The script updates this value to reflect the current UTC Datetime of the system.

Inside ``HKEY_CURRENT_USER\Software\Microsoft\Office\16.0\Common\Roaming``, there's a REG_BINARY named ``RoamingLastSyncTimeOutlook`` which seems to be the counterpart of the ``RoamingLastWriteTimeOutlook`` REG_BINARY value. 

When you run the PowerShell script, close Classic Outlook and open it again. The value of ``RoamingLastWriteTimeOutlook`` will be updated with the current UTC Datetime to indicate that a sync has been made. The Roaming Signature in Outlook Web should reflect the changes you've made to the local ``.htm`` file of your signature.

### Enable/Disable Roaming Signatures

#### Outlook Classic

When Roaming Signatures is enabled on your tenant and Outlook Classic client, you can manage both cloud-based and local signatures at **File** > **Options** > **Mail** > [**Signatures**]. The dropdown **Email account** in the **Signatures and Stationery** window allows you to switch between a roaming and local signature:

<p align="center">
  <img width="748" height="580" alt="2026-02-09 09_13_34-Assinaturas e Papel de Carta" src="https://github.com/user-attachments/assets/17b23c73-534c-4023-b27f-1804689c4956" />
  <br>
  <em>Outlook Classic: Roaming Signatures enabled.</em>
</p>

When Roaming Signature is disabled or not supported by the Outlook email account, the **Signatures and Stationery** window displays only local signatures:

<p align="center">
  <img width="767" height="498" alt="2026-02-09 09_13_34-Assinaturas e Papel de Carta" src="https://github.com/user-attachments/assets/3d33a259-0b28-449c-a206-502b8c38045a" />
  <br>
  <em>Outlook Classic: Roaming Signatures disabled.</em>
</p>

If you are using third-party scripts or tools to manage signatures and want to disable the Roaming Signature feature, the ``DisableRoamingSignatures`` and ``DisableRoamingSignaturesTemporaryToggle`` REG_DWORD values at ``HKEY_CURRENT_USER\Software\Microsoft\Office\16.0\Outlook\Setup`` key control the Roaming Signature feature. By default, they're set to ``0`` (Enabled). You can disable the Roaming Signatures feature in Outlook Classic by setting both values to ``1``. Please note that the existing Roaming Signatures won't be deleted from the device and will be shown as local signatures instead.

When you have Roaming Signatures enabled, the ``New Signature`` and ``Reply-Forward Signature`` REG_SZ values in the ``HKEY_CURRENT_USER\Software\Microsoft\Office\16.0\Outlook\Profiles\Outlook\9375CFF0413111d3B88A00104B2A6676\<ProfileSubKey>`` sub-registry key do not control the default signature used by Outlook when composing and replying to email messages; it seems to be controlled by the ``HKEY_CURRENT_USER\Software\Microsoft\Office\Outlook\Settings\Data`` key values. Once Roaming is disabled, Outlook will resume using the legacy Registry path. Disabling the Roaming Signature feature in Outlook Classic rolls back the current default signature for ``New Signature`` and ``Reply-Forward Signature`` REG_SZ values.

> [!NOTE]
> Please note that when the Roaming Signature feature is disabled at the tenant level by using the [PostponeRoamingSignaturesUntilLater](https://github.com/eduardomozart/CreateSetOutlookSignatureDefault/wiki/Exchange#set-mailboxmessageconfiguration-powershell-cmdlet) parameter in the ``Set-OrganizationConfig`` cmdlet, Outlook Classic is able to sync the Roaming Signature, but other Outlook clients compatible with Roaming Signatures are unable to use them.

#### Exchange Online

When Roaming Signatures are enabled in an Exchange Online tenant, the new Outlook/Web allows you to set up multiple signatures at your mailbox:

<p align="center">
  <img alt="outlook live com_mail_0_options_accounts-category_signatures-subcategory" src="https://github.com/user-attachments/assets/90b71689-ab58-495d-8b39-844d770aafdc" />
  <br>
  <em>Outlook Web (OWA): Roaming Signatures enabled.</em>
</p>

Admins can temporarily disable Roaming Signatures by setting the ``PostponeRoamingSignaturesUntilLater`` parameter in the ``Set-OrganizationConfig`` cmdlet:

* ``$true``: Disables roaming, forces the new Outlook/Web to use ``Set-MailboxMessageConfiguration`` again.
* ``$false``: Enables roaming; the signature will automatically resynchronize.

```powershell
Connect-ExchangeOnline
Set-OrganizationConfig -PostponeRoamingSignaturesUntilLater $true
Get-OrganizationConfig | Select-Object -Property PostponeRoamingSignaturesUntilLater
```

> [!WARNING]
> Please note that changing the ``PostponeRoamingSignaturesUntilLater`` can take up to 24h to apply to a tenant.

When ``PostponeRoamingSignaturesUntilLater`` is set to ``$true``, the option to select multiple signatures will be disabled for the mailboxes of the tenant, and only one signature will be available to set up in **Signatures** in the new Outlook/Web:

<p align="center">
  <img alt="outlook office com_mail_0_options_accounts-category_signatures-subcategory_deeplink=mail%2F0%2F" src="https://github.com/user-attachments/assets/569e5336-e2a0-4a1f-88a5-11c66324e675" />
  <br>
  <em>Outlook Web (OWA): Roaming Signatures enabled.</em>
</p>

## Notes about Shared Mailboxes

When migrating from Roaming Signatures to ``Set-MailboxMessageConfiguration`` PowerShell cmdlet, users of Shared Mailboxes may complain that it's not possible to select multiple signatures to identify which user replied to a message on a Shared Mailbox. This behavior is as intended, as the Outlook Web (OWA) client supports only one signature when [PostponeRoamingSignaturesUntilLater](https://github.com/eduardomozart/CreateSetOutlookSignatureDefault/wiki/Exchange#exchange-online) is set to ``$true``.

The workaround is delegating the Shared Mailbox account (which should already be done; otherwise, the user wouldn't be able to access it) and instructing users to reply to messages through their own Outlook client instead of accessing the Shared Mailbox directly.

Notice that when replying from their account, Exchange may display the sent message in the User's personal **Sent Items** instead of the **Sent Items** of the Shared Mailbox, so other team members won't be able to see who replied to what if the message isn't in the shared **Sent Items**. To ensure the message stays both in the user's **Sent Items** and the shared mailbox, run this command:

```powershell
Connect-ExchangeOnline
Set-Mailbox -Identity "sharedmailbox@contoso.com" -MessageCopyForSentAsEnabled $true -MessageCopyForSendOnBehalfEnabled $true
```

These two parameters control whether a duplicate copy of a sent email is saved into the **Sent Items** of the Shared Mailbox. By default, when a user sends an email "as" or "on behalf of" a shared mailbox, the email is saved in the User's personal Sent Items. These parameters decide if Exchange should also put a copy in the Shared Mailbox's folder so other team members can see it.

* "Send As" means the recipient sees the email as coming directly from the shared mailbox (e.g., ``support@contoso.com``), with no mention of the individual user.
* "Send on Behalf" means the recipient sees something like ``John Doe on behalf of support@contoso.com``.

You can check if the setting has been applied successfully to the Shared Mailbox with the command:

```powershell
Get-Mailbox -Identity "support@contoso.com" | Select-Object -Property MessageCopyForSentAsEnabled, MessageCopyForSendOnBehalfEnabled
```

> [!TIP]
> You can also enable the **Always show From** option in **Settings** > **Compose and reply** in the new Outlook, allowing users to easily identify the account sending a message.

## Notes about New Outlook cache

If you are hosting images (like email signatures or web assets) and they aren't updating for users, it’s likely due to the `Cache-Control` or `Expires` headers set by your hosting provider.

To verify exactly when an image is set to expire, follow these steps:

1. Navigate to the URL where the image is hosted or embedded in Chrome.
1. Press `F12` or `Ctrl + Shift + I`.
1. Click the **Network** tab at the top of the DevTools panel.
1. Refresh the page (`F5`) to capture all requests.
Tip: Ensure "Disable cache" is unchecked if you want to see how the browser is currently treating the file.
1. Click on the specific image file name in the list.
1. Look at the **Headers** tab on the right.
1. Scroll down to **Response** Headers.
1. Find `cache-control: max-age=XXXX` (seconds) or the `expires` timestamp.
1. If `max-age` is a high number (like 31536000), the browser is told to keep that image for a year, which is why updates aren't showing up.

To perform a "hard reset" of the application’s local data, you need to clear the `%LOCALAPPDATA%\Microsoft\Olk` directory. Since this folder contains your local configuration and cached items, renaming it is safer than deleting it—this allows you to revert if needed.

## Notes about Outlook Web (OWA) Sanitization

When you modify your ``.htm`` with local assets in ``<img src>`` tags with Roaming Signatures enabled, it will be automatically uploaded to OWA and hosted by Microsoft. This means you don't need to host the images on your own. But using Roaming Signatures also presents some challenges. Outlook Web (OWA) applies a strict sanitization process for message contents, and it also applies to signatures. Refer to [Template rendering issues](https://github.com/eduardomozart/CreateSetOutlookSignatureDefault/wiki/Template-rendering-issues) for tips on how to optimize your mail signature to obtain a similar look and feel in different email clients.

GIFs with many frames or larger than 1MB often experience a timeout in the OWA rendering engine during saving. Reducing the number of frames or optimizing the GIF may allow the editor to process the `<img>` tag without converting it to text.

## Sources and further reading

1. Reddit: [Automating Signatures in Outlook: Hybrid Guide](https://www.reddit.com/r/sysadmin/comments/1kqvkyu/automa%C3%A7%C3%A3o_de_assinaturas_no_outlook_guia_h%C3%ADbrido/?tl=en).
2. StackOverflow: [Change signature in Outlook Web (OWA) with PowerShell](https://stackoverflow.com/questions/69764573/change-signature-in-outlook-web-owa-with-powershell).
3. Microsoft Community: [Can't no longer change OWA's signature](https://techcommunity.microsoft.com/discussions/windowspowershell/cant-no-longer-change-owas-signature/2907053).
4. Litmus: [Animated GIFs in Email: 10 Tips for Keeping File Sizes Small](https://www.litmus.com/blog/animated-gifs-in-email-10-tips-for-keeping-files-sizes-small).
