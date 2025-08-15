- [[ConditionalAccess]]

# Azure AD-Benutzer zur lokalen Administratorengruppe auf einem Windows-Computer hinzuzufügen

```powershell
Add-LocalGroupMember -Group "Administrators" -Member "AzureAD\max.mustermann@contoso.com"
```

