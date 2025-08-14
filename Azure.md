# Azure AD-Benutzer zur lokalen Administratorengruppe auf einem Windows-Computer hinzuzufügen

- [[ConditionalAccess]]

```powershell
Add-LocalGroupMember -Group "Administrators" -Member "AzureAD\max.mustermann@contoso.com"
```

