# MSITAG
## Weitere Seiten
1. [[Teamviewer ‐ Host]]
1. [[M365]]
1. [[Azure]]
1. [[Windows 11]]


# [[Winutil]]

```powershell
iwr -useb https://christitus.com/win | iex
iex "& { $(irm christitus.com/win) } -Config https://github.com/DievselMaestro/MSITAG/blob/main/MSITAG-CF-Conf.json -Run"
```
Mit Konfiguration Datei:
```powershell
iex "& { $(irm christitus.com/win) } -Config https://github.com/DievselMaestro/MSITAG/blob/main/MSITAG-CF-Conf.json -Run"
```

# Download Outlook (Classic)
```cmd
https://support.microsoft.com/de-de/office/installieren-oder-erneutes-installieren-des-klassischen-outlook-auf-einem-windows-pc-5c94902b-31a5-4274-abb0-b07f4661edf5#download
```

# Dism
```cmd
DISM /Online /Cleanup-Image /RestoreHealth
```
