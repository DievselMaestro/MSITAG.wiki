# Windows 11 - Kompatibilität Tool
```cmd
https://aka.ms/GetPCHealthCheckApp
```

## Windows 11 installation unsupported System
```cmd
setup.exe /product server 
```
# Windows 11 - Home Installation
## Lokalen Benutzer erstellen ohne Microsoft Konto
Bei der Aufforderung Benutzer zu erstellen Tastenkombination `CTRL+F10` drücken. In der Console untenstehenden Befehl eingeben:
```cmd
start ms-cxh:localonly
```

## 2. Die "Bypass"-Methode (Empfohlen)
Anstatt zu versuchen, den lokalen Dialog blind zu erzwingen, kannst du die gesamte Online-Pflicht aushebeln. Das ist der zuverlässigste Weg:

Drücke in der Sprachauswahl/Region-Auswahl `UMSCHALT + F10`.

Tippe folgenden Befehl ein: `OOBE\BYPASSNRO`

Drücke Enter. Der PC startet neu.

Nach dem Neustart hast du im Netzwerk-Bildschirm die Option "`Ich habe kein Internet`".

Klicke darauf und wähle dann "`Mit eingeschränkter Einrichtung fortfahren`". Jetzt kannst du ganz normal einen lokalen Benutzernamen eingeben.