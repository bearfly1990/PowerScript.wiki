### Run SQL File
```sql
sqlcmd -S servername -i script.sql
```
### Alter DB File
```SQL
ALTER DATABASE DBName SET OFFLINE;

ALTER database DBName MODIFY FILE ( NAME pubqa40, filename='${Sql Server DATA Path}\DBName.mdf');
ALTER database DBName MODIFY FILE ( NAME ***, filename='***');
ALTER database DBName MODIFY FILE ( NAME ***, filename='***');

ALTER DATABASE DBName SET ONLINE;
```
### Create Login User
```SQL
CREATE LOGIN DBName WITH PASSWORD = 'password', CHECK_POLICY = OFF
GO

Use DBName;
GO
IF NOT EXISTS(SELECT * FROM sys.database_principals WHERE name = N'DBName')
BEGIN
    CREATE USER [UserName] FOR LOGIN [UserName]
    EXEC sp_addrolemember N'db_owner', N'DBName'
END;

CREATE LOGIN [NJ\xiche] FROM WINDOWS
GO
EXEC master..sp_addsrvrolemember @loginname = N'NJ\xiche', @rolename = N'sysadmin'
```
### Grant Control On Schema
```SQL
GRANT CONTROL ON SCHEMA::PUBREPORT TO DBName;
ALTER USER [DBName] WITH DEFAULT_SCHEMA = SchemaName;
```
### Change DB Owner or Remove User
```sql
SELECT name FROM  sys.schemas WHERE principal_id = USER_ID('METADP')
ALTER AUTHORIZATION ON SCHEMA::db_owner TO dbo
GO
DROP USER METADP
GO

EXEC [DB].dbo.sp_changedbowner @loginame = N'loginame', @map = false
```
### Remove Single User Mode
```sql
sp_who2
KILL 52
ALTER DATABASE [Pub_trunk_Testauto] SET MULTI_USER
GO
```

### Rename DB
```sql
use master
ALTER DATABASE E1 SET SINGLE_USER WITH ROLLBACK IMMEDIATE    
ALTER DATABASE E1 MODIFY NAME = E2
ALTER DATABASE E2 SET MULTI_USER
```

### Backup And Restore DB
```sql
BACKUP DATABASE MyDatabase
TO DISK = 'D:\\SQLBackup\\****.bak'
WITH INIT --overwrite existing

ALTER DATABASE xxx
SET SINGLE_USER WITH ROLLBACK IMMEDIATE
dbcc detachdb(xxx)
RESTORE DATABASE xxx FROM DISK = 'D:\\xxx\\xxx.bak'
WITH REPLACE, RECOVERY
ALTER DATABASE xxx SET MULTI_USER

ALTER DATABASE xxx
SET SINGLE_USER WITH ROLLBACK IMMEDIATE
dbcc detachdb(xxx)
RESTORE DATABASE xxxFROM DISK = '\\172.16.11.23\xxx\xxx.bak'
WITH REPLACE, RECOVERY,
MOVE 'PAMSQLSP1Prm01'   TO 'E:\Data\xxx1.mdf',
MOVE 'PAMSQLSP1data01'  TO 'E:\Data\xxx2.mdf', 
MOVE 'PAMSQLSP1Index01' TO 'E:\Data\xxx3.mdf', 
MOVE 'PAMSQLSP1log01'   TO 'E:\Data\xxx4.ldf'
ALTER DATABASE xxxSET MULTI_USER
use xxx
EXEC sp_changedbowner 'xxx'; 
```
#### RESTORE WITH RESTART
```sql
RESTORE WITH RESTART
```
### Check Records Updates
```sql
DECLARE @before int
SELECT @before = count(*) from mhfsta  where poststatus=67 and trantype=1203 --begin = 5400 end = 59401
WAITFOR DELAY '00:01:00';
DECLARE @after int
SELECT @after = count(*) from mhfsta  where poststatus=67 and trantype=1203 --begin = 5400 end = 59401
select @after - @before

DECLARE @current int 
select @current = count(*) from mhfsta  where poststatus=67 and trantype=1203
select (@current -59400)*1.0 / 54195
```

### sp_who2
```sql
CREATE TABLE #sp_who2 (SPID INT,Status VARCHAR(255),
      Login  VARCHAR(255),HostName  VARCHAR(255),
      BlkBy  VARCHAR(255),DBName  VARCHAR(255),
      Command VARCHAR(255),CPUTime INT,
      DiskIO INT,LastBatch VARCHAR(255),
      ProgramName VARCHAR(255),SPID2 INT,
      REQUESTID INT)
INSERT INTO #sp_who2 EXEC sp_who2
SELECT      *
FROM        #sp_who2
-- Add any filtering of the results here :
WHERE       DBName <> 'master'
-- Add any sorting of the results here :
ORDER BY    DBName ASC
 
DROP TABLE #sp_who2
```
### Get File Name from full path
```sql
select TestVersion, RIGHT(APPVersion, CHARINDEX('\', REVERSE(APPVersion))-1) APPVersion, Computer, TotalTimeMinutes, 
RIGHT(TestCaseName, CHARINDEX('\', REVERSE(TestCaseName))-1) TestCaseName, CostTimeMinutes, FailedLoadProcess
from TestResult TR, TestDetail TD, TestCase TC
where TD.TestResultID = TR.ID and TD.TestCaseID = TC.ID and TestVersion = 'xxxx'
``` 

### Count workdays in one month
```sql
update @Table_MonthPeriod 
set WorkDayNums = 
    (DATEDIFF(dd, StartDate, EndDate) + 1)
    -(DATEDIFF(wk, StartDate, EndDate) * 2)
    -(case when DATENAME(dw, StartDate) = 'Sunday' then 1 else 0 end)
    -(case when DATENAME(dw, EndDate) = 'Saturday' then 1 else 0 end)	
```

### Calc DB Size
```sql
DECLARE @command VARCHAR(5000)   
DECLARE @DBInfo TABLE   
( ServerName VARCHAR(100),   
DatabaseName VARCHAR(100),   
PhysicalFileName NVARCHAR(520),   
FileSizeMB DECIMAL(10,2),   
SpaceUsedMB DECIMAL(10,2),   
FreeSpaceMB DECIMAL(10,2), 
FreeSpacePct varchar(8) 
) 

SELECT @command = 'Use [' + '?' + '] SELECT   
@@servername as ServerName,   
' + '''' + '?' + '''' + ' AS DatabaseName   , filename 
    , convert(decimal(12,2),round(a.size/128.000,2)) as FileSizeMB 
    , convert(decimal(12,2),round(fileproperty(a.name,'+''''+'SpaceUsed'+''''+')/128.000,2)) as SpaceUsedMB 
    , convert(decimal(12,2),round((a.size-fileproperty(a.name,'+''''+'SpaceUsed'+''''+'))/128.000,2)) as FreeSpaceMB, 
    CAST(100 * (CAST (((a.size/128.0 -CAST(FILEPROPERTY(a.name,' + '''' + 'SpaceUsed' + '''' + ' ) AS int)/128.0)/(a.size/128.0)) AS decimal(4,2))) AS varchar(8)) + ' + '''' + '%' + '''' + ' AS FreeSpacePct 
from dbo.sysfiles a' 

INSERT INTO @DBInfo 
EXEC sp_MSForEachDB @command   

select *
, ([Sum of SpaceUsedMB] + [Sum of FreeSpaceMB]) as [Total]
, (100 * [Sum of FreeSpaceMB] / ([Sum of SpaceUsedMB] + [Sum of FreeSpaceMB])) as [Free % ]
from
(
	SELECT ServerName, 
	DatabaseName, 
	sum(FileSizeMB) as [Sum of FileSizeMB], 
	sum(SpaceUsedMB) as [Sum of SpaceUsedMB], 
	sum(FreeSpaceMB) as [Sum of FreeSpaceMB]
	--, sum(FreeSpacePct) this is not reasonable
	from @DBInfo
	group by ServerName, DatabaseName
)A
```

### Shrink DB
```sql
DBCC SHRINKDATABASE (DBName, 10) 
```