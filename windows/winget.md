# winget

Package Management on Windows now supports the `winget` command-line tool.

## Examples

* `winget show Git.Git`
  * `winget install Git.Git --scope user`
  * If the user does Not have administrative privileges, it can/will install in user-mode (single-user non-privileged install).
* `winget install Mozilla.Firefox.ESR.MSIX --scope user`
  * The Extended Support Release (ESR) `Mozilla.Firefox.ESR.MSIX` continues to work for winget `user` scope installs.
  * After v137.0.1 `Mozilla.Firefox` Non-ESR package switched to `nullsoft` installer only supporting `machine` winget installs.
* `winget install WinSCP.WinSCP --scope user`

## Download for Offline Install

For offline install needs, try the [`winget download` command][1].
* One app to try this with: "Windows Notepad [9MSMLRH6LZF3]"
* If applicable also try `--skip-license`

## Troubleshooting

* [install][2] options `--verbose` and `--open-logs` may be useful for troubleshooting installs.

[1]: https://learn.microsoft.com/en-us/windows/package-manager/winget/download
[2]: https://learn.microsoft.com/en-us/windows/package-manager/winget/install
