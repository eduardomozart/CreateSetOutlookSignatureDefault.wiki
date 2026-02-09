> [!IMPORTANT]
> ‼️ ‼️ ‼️ 
> 
> This is a WIP feature!
> 
> ‼️ ‼️ ‼️

Exchange offers two ways to set up signatures for mailboxes:

1. ``Set-MailboxMessageConfiguration`` PowerShell cmdlet.
2. Roaming Signatures.

## ``Set-MailboxMessageConfiguration`` PowerShell cmdlet

The [Set-MailboxMessageConfiguration](https://learn.microsoft.com/en-us/powershell/module/exchangepowershell/set-mailboxmessageconfiguration?view=exchange-ps) PowerShell cmdlet is used to configure Outlook on the web (OWA) settings for a specific mailbox in on-premises Exchange and the cloud-based service (Exchange Online).

The account used must have the appropriate permissions to run the ``Set-MailboxMessageConfiguration`` cmdlet within your Exchange organization.

Once connected, you can set the HTML signature to be automatically added to new messages and replies for a user's mailbox (this only applies to Outlook on the web/OWA and the new Outlook client). It does not apply signatures to classic desktop Outlook for Windows (which uses local settings). The ``Set-MailboxMessageConfiguration`` PowerShell cmdlet does not directly work for setting signatures in the Outlook for iOS and Android apps.

If the signature doesn't appear after running the command, verify the user's OWA settings directly or check the command's success using:

```powershell
Get-MailboxMessageConfiguration -Identity "user@contoso.com" | Format-List SignatureHtml, AutoAddSignature, AutoAddSignatureOnReply
```

## Roaming Signatures

# Roaming Signatures

The Outlook roaming email signature feature enables users with a Microsoft 365 or Outlook.com account to sync their Outlook signature across their different devices. Signatures are now stored directly in the user's mailbox in Exchange Online. This allows the signature to be the same in Outlook Classic (Windows), Outlook Web (OWA), and the New Outlook (which only supports Outlook on Windows). For instance, when you create your own Outlook signature on your Office PC 1, this signature will also be available in Outlook on your Office PC 2, if you have one.

> [!NOTE]
> If a client is hosting their own Exchange Server, the feature will not be applicable.

## Requirements

Roaming Signatures (cloud signatures) are a feature exclusive to Outlook for Microsoft 365. They are not available in perpetual license versions, such as Outlook 2016, 2019, or 2021.

### Outlook Classic

For Outlook Classic, the minimum version and build requirements are:

* Current Channel: Version 2210 (Build 15726.20202) or higher.
* Monthly Enterprise Channel: Version 2303 (Build 16227.20212) or higher.
* Semi-Annual Enterprise Channel: Version 2302 or higher.

## Reverse engineering of Roaming Signatures (Outlook Classic)

The internals of Roaming Signatures in Outlook Classic do not seem to be disclosed anywhere, so I decided to take a look and reverse engineer its mechanism.

> [!WARNING]
> Please note that this is a personal study on the subject and may be incorrect or subject to change in future versions of Classic Outlook, and may only be applicable to Classic Outlook.

Outlook Classic saves local and roaming signatures in the ``%AppData%\Microsoft\Signatures`` folder. Roaming signatures folders require the format ``Default (eduardo.oliveira@contoso.com)``, where ``Default`` is the signature name and ``eduardo.oliveira@contoso.com`` is the Outlook email account address. You can check if a signature is a local or Roaming Signature in **File** > **Options** > **Mail** > [**Signatures**]. The dropdown **Email account** allows you to select between a roaming and local signature.

With Outlook Classic, saving the signature in the ``%AppData%\Microsoft\Signatures`` folder (even with the nomenclature of Roaming Signature) does not automatically create a new Roaming Signature, and updating the ``.htm`` file of an existing Roaming Signature locally does not sync it with the cloud.

Here's a minimal PowerShell concept that allows you to manually update the ``.htm`` file and trigger a roaming signature update on an existing roaming signature in Outlook Classic (Version 2601) with Exchange Online:

```powershell
# 1. Define your User and Signature Name
$UserEmail = "eduardo.oliveira@virtueyes.com.br"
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

try {
    # 7. Read the current binary data
    $CurrentBytes = (Get-ItemProperty -Path $ProfilePath -Name $Name -ErrorAction Stop).$Name
    
    # 8. Convert bytes to an Integer (Int64)
    # The registry stores it as Little Endian, which BitConverter handles automatically on Windows
    $CurrentInt = [BitConverter]::ToInt64($CurrentBytes, 0)
    
    Write-Host "Current Version: $CurrentInt (Hex: $([BitConverter]::ToString($CurrentBytes)))" -ForegroundColor Yellow

    # 9. Increment by 1
    $NewInt = $CurrentInt + 1
    
    # 10. Convert back to Bytes
    $NewBytes = [BitConverter]::GetBytes([long]$NewInt)

    # 11. Write back to Registry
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

# 12. Update the values in the registry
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

2. The ``HKEY_CURRENT_USER\Software\Microsoft\Office\Outlook\Settings`` registry key (specifically under ``\Data``) stores cached cloud settings for Outlook, which synchronize across devices, including preferences like pinning, signature settings, and signature roaming. You can check if the account is a Microsoft 365/Outlook.com one if it has subkeys corresponding to their email account in Outlook Classic. This key is used and created only by Outlook Classic (it does not apply for New Outlook).

3. It parses the ``eduardo.oliveira@contoso.com_roaming_signature_list`` REG_SZ value, which contains a JSON structure similar to:

```json
{"name":"roaming_signature_list","itemClass":"RoamingSetting","id":"RgAAAABDtyTS8ET2RbSxKe90JlSVBwDza9OqCq8tTqn6wagOqYSLAAAAAIAlAADza9OqCq8tTqn6wagOqYSLAAABRkqVAAAA0","scope":"eduardo.oliveira@contoso.com","parentSetting":"","secondaryKey":"","status":"SYNCEDTOSERVICE","type":"BlobArray","timestamp":0,"metadata":"","value":"Default,Test","isFirstSync":"false","source":"UserOverride"}
```

Note that, in the above example, we have two signatures defined on the cloud in the ``value`` field: "Default" and "Test".

4: The script takes two approaches:

4A: Update the ``status`` field to ``PENDINGSYNC`` to indicate that a change has been made on Outlook Classic and this change should be synced with Exchange Online.

4B: Add the signature name ``Default`` to the Roaming Signature list if it's not there yet.

5. Applies the changes to the ``eduardo.oliveira@contoso.com_roaming_signature_list`` value in the registry.

6. Define the Profile Path (it's a well-known value; you don't need to change this) to ``HKCU:\Software\Microsoft\Office\16.0\Outlook\Profiles\Outlook\9375CFF0413111d3B88A00104B2A6676``.

7 through 11. Every time you change a roaming setting in Outlook, Outlook increases the ``LastChangeVer`` REG_SZ value in the registry. It parses the current ``LastChangeVer`` value and increases it by one.

12. The Office suite seems to use a REG_BINARY value ``RoamingLastWriteTimeOutlook`` at ``HKEY_CURRENT_USER\Software\Microsoft\Office\16.0\Common\Roaming`` to indicate the last time a change has been made on Outlook. The script updates this value to reflect the current UTC Datetime of the system.

Inside ``HKEY_CURRENT_USER\Software\Microsoft\Office\16.0\Common\Roaming``, there's a REG_BINARY named ``RoamingLastSyncTimeOutlook`` which seems to be the counterpart of the ``RoamingLastWriteTimeOutlook`` REG_BINARY value. 

When you run the PowerShell script, close Classic Outlook and open it again. The value of ``RoamingLastWriteTimeOutlook`` will be updated with the current UTC Datetime to indicate that a sync has been made. The roaming signature in Outlook Web should reflect the changes you've made to the local ``.htm`` file of your signature.

## Enable/Disable roaming signatures

### Outlook Classic

If you are using third-party scripts or tools to manage signatures and need to disable Roaming to maintain the local default, the registry value is: ``HKEY_CURRENT_USER\Software\Microsoft\Office\16.0\Outlook\Setup``

The REG_DWORD values ``DisableRoamingSignatures`` and ``DisableRoamingSignaturesTemporaryToggle`` seem to control the Roaming Signature feature. By default, they're set to ``0`` (Enabled). You can disable the Roaming Signatures feature in Outlook Classic by setting both values to ``1``.

<img width="748" height="580" alt="2026-02-09 09_11_26-Assinaturas e Papel de Carta" src="https://github.com/user-attachments/assets/522b9b7f-7391-445f-b378-0a82055a9c6d" />
Remote signature enabled.

<img width="767" height="498" alt="2026-02-09 09_13_34-Assinaturas e Papel de Carta" src="https://github.com/user-attachments/assets/8de03719-b896-4e31-ace9-6a791ad61269" />
Remote signature disabled

When you have roaming signatures enabled, the REG_SZ values ``New Signature`` and ``Reply-Forward Signature`` in the sub-registry key ``HKEY_CURRENT_USER\Software\Microsoft\Office\16.0\Outlook\Profiles\Outlook\9375CFF0413111d3B88A00104B2A6676\<ProfileSubKey>`` do not seem to control the default signature used by Outlook when composing and replying to email messages; it seems to be controlled by the ``HKEY_CURRENT_USER\Software\Microsoft\Office\Outlook\Settings\Data`` key values.

### Exchange On-line

Also notice that the ``PostponeRoamingSignaturesUntilLater`` on Exchange Online may also affect the functionality of Roaming Signatures. This setting postpones the implementation of roaming signatures for Outlook clients in a tenant. By default, it's set to ``False`` (Roaming Signatures is enabled). You can check it by running the following commands in PowerShell:

```powershell
Import-Module ExchangeOnlineManagement
Connect-ExchangeOnline
Get-OrganizationConfig | Select-Object PostponeRoamingSignaturesUntilLater
```

If it returns ``True``, it means that some admin had temporarily disabled the Roaming Signature feature. You can enable Roaming Signatures by running the command:

```powershell
Set-OrganizationConfig -PostponeRoamingSignaturesUntilLater $false
```

> [!WARNING]
> Please note that changing the ``PostponeRoamingSignaturesUntilLater`` can take up to 24h to apply to your tenant.

<img width="1506" height="769" alt="outlook office com_mail_0_options_accounts-category_signatures-subcategory_deeplink=mail%2F0%2F" src="https://github.com/user-attachments/assets/569e5336-e2a0-4a1f-88a5-11c66324e675" />
Roaming Signature disabled

<img width="1506" height="769" alt="outlook live com_mail_0_options_accounts-category_signatures-subcategory" src="https://github.com/user-attachments/assets/90b71689-ab58-495d-8b39-844d770aafdc" />
Roaming Signature enabled

You can check the current user signature with the command:

```powershell
Get-MailboxMessageConfiguration eduardo.oliveira@contoso.com
```

<img width="565" height="154" alt="image" src="https://github.com/user-attachments/assets/47bd32ec-e27d-4350-b795-e99ac9bf1ce2" />

> [!WARNING]
> This method does not support Base64 and ``file://`` URIs for ``img`` tags, which means you need to upload the signature images elsewhere.

If the user had a Roaming Signature before in Outlook Classic, you need to [disable Roaming Signatures on Outlook Classic](https://github.com/eduardomozart/CreateSetOutlookSignatureDefault/wiki/Roaming-signatures/#outlook-classic-1).

Please note that the existing Roaming Signature won't be deleted from the device and will be shown as local signatures instead. Disabling the Roaming Signature feature in Outlook Classic does not change the current default signature for ``New Signature`` and ``Reply-Forward Signature``.

#### Outlook Web (OWA) Sanitization

When you modify your ``.htm`` with local assets in ``img src`` tags, it will be automatically uploaded to OWA and hosted by Microsoft. This means you don't need to host the images on your own. But using roaming signatures also brings some challenges. Outlook Web (OWA) applies a strict sanitization process for message contents, and it also applies to signatures. Refer to [Template rendering issues](https://github.com/eduardomozart/CreateSetOutlookSignatureDefault/wiki/Template-rendering-issues) for tips on how to optimize your mail signature to obtain a similar look and feel in both platforms.
