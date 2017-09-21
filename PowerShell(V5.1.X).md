## PowerShell(v5.1.x)
### Get Current Version
```PowerShell
$PSVersionTable  
$PSVersionTable.PSVersion  
Get-Host | Select Version    
```
### Get File Full Name
```PowerShell
$file = Get-ChildItem -Path GetPs*.ps1
$file.FullName 
```