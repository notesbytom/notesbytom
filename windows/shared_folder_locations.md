# Shared Folder Locations

Notes about some common shared folders on Windows.

## Windows Shared Folder Lookup

| PowerShell Lookup      | Default Path      |
|------------------------|-------------------|
| `$Env:PUBLIC`          | `C:\Users\Public` |
| `$Env:ALLUSERSPROFILE` | `C:\ProgramData`  |
| `[System.Environment]::GetFolderPath([System.Environment+SpecialFolder]::CommonPrograms)` | See below shared start menu |
| `[System.Environment]::GetFolderPath([System.Environment+SpecialFolder]::CommonDesktopDirectory)` | See below shared desktop |
| `[System.Environment]::GetFolderPath([System.Environment+SpecialFolder]::CommonDocuments)` | See below shared documents |

## Shared Folder Examples

| Path                                                            | Note                                                                  |
|-----------------------------------------------------------------|-----------------------------------------------------------------------|
| `"$Env:ALLUSERSPROFILE\Microsoft\Windows\Start Menu\Programs\"` | Shared Start Menu Entries - Privilege Elevation required for changes. |
| `"$Env:PUBLIC\Desktop"`                                         | Shared Desktop - Privilege Elevation required for changes.            |
| `"$Env:PUBLIC\Documents" `                                      | Shared Documents                                                      |
| `"$Env:PUBLIC\Downloads"`                                       | Shared Downloads                                                      |

## SpecialFolder Enum Names

DotNet `System.Environment` has an Enumerated Type `SpecialFolder` which is used with the `GetFolderPath` method to lookup folder paths.
You can use PowerShell to list all the special folder names, but sadly "Downloads" is not one of the folder names provided there.

`[System.Enum]::GetNames([System.Environment+SpecialFolder]) | Sort-Object`
