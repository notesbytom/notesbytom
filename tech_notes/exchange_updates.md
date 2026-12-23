# Exchange Updates

Exchange Security Updates (SU) from the Catalog are in *.cab form. Inside the CAB file is a *.msp patch file.

Apparently the \*.msp must be installed with ELEVATED PRIVILEGES. 
For example, from Elevated PowerShell or CMD window with:
* `msiexec /update Drive:\Path\To\UpdateFile.msp`

This is often an issue as double-clicking the MSP won't run with the correct privileges.

To help resolve this issue, EXE Package files are also published in the Microsoft Download center (NOT in the Update Catalog).

It is recommended to use the EXE Packages because they include logic that will require elevation to proceed with the install.

Read the linked article for more detail from Microsoft.

## Malware Filtering Update Settings

* [`Set-MalwareFilteringServer`][4] cmdlet documentation
* Filtering Information Processing Framework Service (FIPFS)
* The `Set-MalwareFilteringServer -UpdateFrequency` option can be adjusted between 1 and 38880 minutes with a default of 60 minutes.
  * The maximum 38880 minutes is 27 days.
* Some scripts are provided to [enable or disable the integrated Antimalware Scanning feature][5].
  * `$env:ExchangeInstallPath\Scripts\Disable-AntimalwareScanning.ps1`
  * `$env:ExchangeInstallPath\Scripts\Enable-Antimalwarescanning.ps1`

## Troubleshooting

There are some good troubleshooting resources provided by Microsoft for Exchange including:
* [OWA or ECP stops working after you install a security update][3]

## References

* [New Exchange Server Security Update and Hotfix Packaging][1]
* [Microsoft Standard Installer command-line options][2]

[1]: https://techcommunity.microsoft.com/t5/exchange-team-blog/new-exchange-server-security-update-and-hotfix-packaging/ba-p/3301819
[2]: https://learn.microsoft.com/en-us/windows/win32/msi/standard-installer-command-line-options
[3]: https://learn.microsoft.com/en-us/troubleshoot/exchange/client-connectivity/owa-stops-working-after-update
[4]: https://learn.microsoft.com/en-us/powershell/module/exchangepowershell/set-malwarefilteringserver?view=exchange-ps
[5]: https://learn.microsoft.com/en-us/exchange/antispam-and-antimalware/antimalware-protection/antimalware-procedures#use-the-exchange-management-shell-to-enable-or-disable-malware-filtering-on-mailbox-servers
