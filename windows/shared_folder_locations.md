# Shared Folder Locations

Notes about some common shared folders on Windows.

## Windows Shared Folder Lookup

| Environment Variable   | Default Path      |
|------------------------|-------------------|
| `$Env:PUBLIC`          | `C:\Users\Public` |
| `$Env:ALLUSERSPROFILE` | `C:\ProgramData`  |

## Shared Folder Examples

| Path                                                            | Note                                                                  |
|-----------------------------------------------------------------|-----------------------------------------------------------------------|
| `"$Env:ALLUSERSPROFILE\Microsoft\Windows\Start Menu\Programs\"` | Shared Start Menu Entries - Privilege Elevation required for changes. |
| `"$Env:PUBLIC\Desktop"`                                         | Shared Desktop - Privilege Elevation required for changes.            |
| `"$Env:PUBLIC\Documents" `                                      | Shared Documents                                                      |
| `"$Env:PUBLIC\Downloads"`                                       | Shared Downloads                                                      |
