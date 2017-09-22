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
### Get Current Dir
```Powershell
# Get Command
$CurrentDir = Split-Path $MyInvocation.MyCommand.Path
Write-Host $CurrentDir
#write-output $CurrentDir | out-file -filepath C:\temp\a.txt
```
### Move File
```Powershell
Move-Item $FileFrom $FolderTo -force
```
### Copy File
```Powershell
Copy-Item $FileFrom $FolderTo -Recurse
Copy-Item $FileFrom -Destination "$FolderTo/test2.txt" -Recurse
```