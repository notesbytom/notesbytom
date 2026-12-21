# winget

Package Management on Windows now supports the `winget` command-line tool.

## Examples

* `winget show Git.Git`
  * `winget install Git.Git --scope user`
  * If the user does Not have administrative privileges, it can/will install in user-mode (single-user non-privileged install).
* Mozilla Firefox User-Scope Install Example(s)
  * `winget install Mozilla.Firefox.MSIX --scope user`
  * Extended Support Release (ESR): `winget install Mozilla.Firefox.ESR.MSIX --scope user` 
  * The Non-MSIX packages seem to support Only Machine-Scope installs.
* `winget install WinSCP.WinSCP --scope user`

## Download for Offline Install

For offline install needs, try the [`winget download`][1] command.
* Some Windows 11 `msstore` sourced MSIX apps to try this with:
  * `Windows Notepad [9MSMLRH6LZF3]`
    * Also known as `Microsoft.WindowsNotepad`
  * `Paint [9PCFS5B6T72H]`
  * `Snipping Tool [9MZ95KL8MR0L]`
    * Also known as `Microsoft.ScreenSketch`
* Some Windows 11 `winget` sourced MSIX apps to try this with:
  * `Microsoft.AppInstaller`
    * Also known as `Microsoft.DesktopAppInstaller` or just `winget`
  * `Microsoft.WindowsTerminal`
* If applicable try options like `--skip-license`, `--accept-package-agreements`, `--architecture x64`
* There is an odd bug for winget with the msstore source where many apps show `PackageVersion: Unknown`

## Troubleshooting

* [install][2] options `--verbose` and `--open-logs` may be useful for troubleshooting installs.
  * This is especially helpful when troubleshooting `--scope user` installs.
* User Scope installs might be found under `$env:LOCALAPPDATA\Programs\...`
* Log files go to a folder listed by `winget --info`
  * ```powershell
    $match = winget.exe --info | select-string '^Logs[ ]+(.*)$' | select-object -expandproperty Matches
    explorer.exe "$([Environment]::ExpandEnvironmentVariables($match.Groups[1].Value))"
    ```
  * Defaults to `Local State\DiagOutputDir` in the winget LOCALAPPDATA folder.
 
## Self-Hosting Winget Source of Package Installers

In addition to development and testing, self-hosting package installers as a local `winget source`
is useful for offline and air-gapped environments. There are some hints about how to do this in
the `winget-cli` source code `AppInstallerCLIE2ETests` project.

* End-to-end testing [WinGetSourceCreator and IndexCreationTool][3]
  * Binaries are not provided, so building from source is necessary.
  * Review `winget-cli` source code "[Developer guidance][4]" for building hints.
    * Including Sections: Prerequisites, Building the client, Running End-to-End Tests
    * Consider using a Solution Filter `.slnf` to build only the desired project(s) from the solution.
* [Repository File Structure][5] for manifest file(s)
  * *Add your manifest files to the repository in the following folder structure: manifests / letter / publisher / application / version*
* Practical Example using IndexCreationTool
  * [winget-pkgs-selfhost][6] project by pl4nty on github
* If multiple sources host the same package, there is a new `--priority` option to the `source add` and `source edit` commands.
  * https://github.com/microsoft/winget-cli/blob/master/doc/release-notes-archive/ReleaseNotes.1.30.md

[1]: https://learn.microsoft.com/en-us/windows/package-manager/winget/download
[2]: https://learn.microsoft.com/en-us/windows/package-manager/winget/install
[3]: https://github.com/microsoft/winget-cli/blob/master/src/AppInstallerCLIE2ETests/README.md#wingetsourcecreator
[4]: https://github.com/microsoft/winget-cli/blob/master/doc/Developing.md
[5]: https://learn.microsoft.com/en-us/windows/package-manager/package/repository
[6]: https://github.com/pl4nty/winget-pkgs-selfhost
