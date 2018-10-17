<!-- TOC -->

- [CMD/Batch Scripts](#cmdbatch-scripts)
    - [Details](#details)
        - [Get Date Time](#get-date-time)
        - [Copy ShortCut To Desktop](#copy-shortcut-to-desktop)
        - [Handle Dir](#handle-dir)
        - [Calculate lines of a txt file](#calculate-lines-of-a-txt-file)
        - [Map driver with VM and copy files](#map-driver-with-vm-and-copy-files)
        - [Init Work](#init-work)
        - [RDP Could Not Copy/Paste](#rdp-could-not-copypaste)
        - [Restore DB/Service at remote VM](#restore-dbservice-at-remote-vm)
        - [CD to UNC Path](#cd-to-unc-path)
        - [Restart Progress](#restart-progress)
        - [Add user to administrator](#add-user-to-administrator)
        - [Map Folder as a Driver](#map-folder-as-a-driver)
        - [Kill Task with Username](#kill-task-with-username)
        - [Add folder to path](#add-folder-to-path)
<!-- /TOC -->

# CMD/Batch Scripts

CMD/Batch Scripts used in daily

## Details

Below it's the details for the scripts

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
cd /d %~dp0
pushd \\UNC\path

Set currentDir=%~dp0
echo %currentDir%

md test
rename test Fine
rd Fine
```

### Calculate lines of a txt file

```Batch
@echo off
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
@echo off
net use h: "\\nj.pfs.net\departments\Development\Team Engineering"
mklink /D %USERPROFILE%\Links\xiche "\\nj.pfs.net\departments\Development\Team Engineering\xiche"
%SystemRoot%\explorer.exe "\\nj.pfs.net\departments\Development\Team Engineering\xiche"
xcopy /Y "\\nj.pfs.net\departments\Development\Team Engineering\Notepad++" %USERPROFILE%\Desktop\Notepad++\
mklink "%USERPROFILE%\Desktop\Notepad++.exe.link" "%USERPROFILE%\Desktop\Notepad++\Notepad++.exe"
```

### RDP Could Not Copy/Paste

```Batch
taskkill -im rdpclip.exe -f
taskkill /f /im iexplore.exe /t
rdpclip
```

### Restore DB/Service at remote VM

```Batch
@echo off
timeout 5
schtasks.exe /Run /S ServerName /TN "Restore Task"
timeout 120
echo Stop the services in ServerName
sc \\ServerName stop "Service Name [TESTAUTO]"
timeout 60
echo start the services in pfs-pamrepqa01
sc \\ServerName start "Service Name [TESTAUTO]"
timeout 60
sc \\server config ServiceName obj= Domain\user password= pass
```

### CD to UNC Path

```
@echo off
IF EXIST "\\xxx\xxx\Python36" SET PATH=%PATH%;"\\xxx\xxx\Python36"
cd "%~dp0" && (
    echo CD to %cd%.
) || (
    echo Map Path to T:
    net use T: /delete /y
    net use T: "%~dp0."
    cd /d T:
)
python SearchStringInFiles.py
paus
```

### Restart Progress

```batch
@echo off
CD /d C:\HostProxy800\HostProxy\
echo check HostProxy.exe
tasklist /FI "IMAGENAME eq HostProxy.exe" 2>NUL | find /I /N "HostProxy.exe">NUL
if "%ERRORLEVEL%"=="0" (
    echo HostProxy.exe is running...
    echo restart HostProxy.exe...
    taskkill /f /im HostProxy.exe /t
    HostProxy.exe
) else (
    echo HostProxy.exe is not running...
    echo start HostProxy.exe...
    HostProxy.exe
)
pause
```

### Add user to administrator

```batch
net localgroup administrators corp\e653129 /add
net localgroup administrators corp\e653481 /add
pause
```

### Map Folder as a Driver

```batch
subst U: c:\XXX
```

### Kill Task with Username

```batch
taskkill /F /T /IM foo.exe /FI "USERNAME eq target_user"
```

### Add folder to path

```batch
setx /M path "%path%;C:\your\path\here\"
```
