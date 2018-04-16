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
IF NOT EXISTS(SELECT * FROM sys.database_principals WHERE name = N'Pub52_QA')
BEGIN
    CREATE USER [DBName] FOR LOGIN [DBName]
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

### When DB is "Restoring..."
```sql
dbcc detachdb(METPDI)
RESTORE DATABASE METPDI FROM DISK = 'D:\\SQLBackup\\METPDI_BASE_20180411.bak'
WITH REPLACE, RECOVERY
```