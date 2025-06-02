# 🛠 ORCA (Microsoft 365 Secure Score Analyzer)
## 🔍 Was ist ORCA?
ORCA steht für "Organization Risk & Compliance Analyzer" und ist ein PowerShell-Modul von Microsoft, das speziell zur Sicherheitsanalyse von Microsoft 365-Umgebungen entwickelt wurde. Es analysiert Konfigurationen und Sicherheitsrichtlinien deines Tenants und generiert auf dieser Basis einen übersichtlichen Sicherheitsreport – ideal zur Identifikation von Schwachstellen und Verbesserungspotenzialen im Bereich Compliance und Security.

# 📦 Installation
Um ORCA zu installieren, verwende folgenden PowerShell-Befehl:
```powershell
Install-Module -Name ORCA
```
Dieser Befehl lädt das Modul aus der PowerShell Gallery und installiert es lokal, damit du mit der Analyse beginnen kannst.

# 📊 Ausführen der Analyse
Nach der Installation kannst du mit dem folgenden Befehl sofort einen Sicherheitsreport erstellen:
```powershell
Get-ORCAReport
```
Dieser Befehl führt eine Analyse deines Microsoft 365 Tenants durch und erstellt einen HTML-Report, der detaillierte Informationen zu Themen wie:
* Azure AD-Konfiguration
* Bedrohungsschutz
* Geräteverwaltung
* Richtlinien-Compliance
* MFA-Einstellungen
* Secure Score Bewertungen

beinhaltet.

# 🎯 Wann und wofür sollte man ORCA nutzen?
* Sicherheitsaudits vor oder nach einer Microsoft 365-Migration
* Überprüfung von Compliance-Richtlinien
* Regelmäßige Sicherheitsbewertungen im IT-Betrieb
* Berichtserstellung für IT-Leitung oder Audits
* Vorbereitung auf Microsoft Secure Score Reviews

# 📌 Hinweis
ORCA benötigt entsprechende Administratorrechte und API-Zugriff auf deinen Microsoft 365 Tenant. Stelle sicher, dass du über die nötigen Berechtigungen verfügst.