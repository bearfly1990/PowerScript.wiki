### Get Current Dir
```Batch
@echo off
Set currentDir=%~dp0
echo %currentDir%
```

### Get Date Time
```Batch
@echo off
::First check the default format in your system(win)
echo %date%
echo %time%
::Split the default date / time string to generate your own date format
for /f "tokens=1-3 delims=/ " %%1 in ("%date%") do set formatedTime=%%1%%2%%3
for /f "tokens=1-3 delims=.: " %%1 in ("%time%") do set formatedTime=%formatedTime%-%%1%%2%%3
echo %formatedTime%
```

### Copy ShortCut To Desktop
```Batch
@echo off
set "from1=C:\ProgramData\Microsoft\Windows\Start Menu\Programs\${App}\*.link"
set "to=%userprofile%\DeskTop"
xcopy /c /d /y "%from1%" "%to%"
```

### Handle Dir
```Batch
@echo off
Dir
md test
rename test Fine
rd Fine
Pause
```

### Calculate lines of a txt file
```Batch
@echo off
cls
setlocal EnableDelayedExpansion
set "cmd=findstr /R /N "^^" Trade_15Ports.csv | find /C ":""

for /f %%a in ('!cmd!') do set number=%%a
echo %number%
```

### Map driver with VM and copy files
```Batch
@ECHO OFF
vol h: >nul 2>nul
if errorlevel 1 (
    net use h: \\ServerName\c$ "password" /user:"domain\user"
) else (
    :: if not errorlevel 0 echo fail to connnect to remote machine
    :: /s in clude sub directory  /d only copy the updated files(date newer)
    xcopy /s /c /d /y /EXCLUDE:c:\Users\eid\Desktop\uncopy.txt "c:\Users\eid\Desktop\Company" h:\Users\user\Desktop\LocalBK\Company
)
```

### Init Work
```Batch
mklink /D %USERPROFILE%\Links\xiche \\Server\folder\xiche
start \\Server\folder\xiche
start \\Server\folder\xiche\Notepad++\Notepad++.exe
```