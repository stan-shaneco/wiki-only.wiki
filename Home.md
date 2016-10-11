Welcome to the wiki-only wiki!
```
USE EStore
DECLARE @newLineChar AS CHAR(2) = CHAR(13) + CHAR(10)
DECLARE @groupname VARCHAR(100) = 'AdminShoppingBag'

SELECT 'IF NOT EXISTS(SELECT SettingKey FROM AdminSetting WHERE GroupName = ''' + @groupname + ''' AND SettingKey = '''+ SettingKey + ''')' + @newLineChar +
'BEGIN' + @newLineChar +
'	INSERT INTO AdminSetting VALUES(''' + @groupname + ''',''' + SettingKey + ''',''' + SettingValue + ''',' + CONVERT(varchar(1), LoadOnWebStartup) + ',' + CONVERT(varchar(1), LoadOnEStoreSVCStartup) + ',' + CONVERT(varchar(1), LoadOnEStoreCatalogSVCStartup) + ',' + CONVERT(varchar(1), LoadOnEStoreUserSVCStartup) + ',''' + case when Notes is null then '' else Notes end + ''')' + @newLineChar +
'END' + @newLineChar +
'ELSE BEGIN' + @newLineChar +
'	UPDATE AdminSetting SET SettingValue = ''' + SettingValue + ''', LoadOnWebStartup = ' + CONVERT(varchar(1), LoadOnWebStartup) + ', LoadOnEStoreSVCStartup = ' + CONVERT(varchar(1), LoadOnEStoreSVCStartup) + ', LoadOnEStoreCatalogSVCStartup = ' + CONVERT(varchar(1), LoadOnEStoreCatalogSVCStartup) + ', LoadOnEStoreUserSVCStartup = ' + CONVERT(varchar(1), LoadOnEStoreUserSVCStartup) + ', Notes = ''' + case when Notes is null then '' else Notes end + ''' WHERE GroupName = ''' + @groupName + ''' AND SettingKey = ''' + SettingKey + '''' + @newLineChar +
'END' + @newLineChar + @newLineChar
from AdminSetting where groupname = @groupname
order by AdminSettingId, SettingKey
```
