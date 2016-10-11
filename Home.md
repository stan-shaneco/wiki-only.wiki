Welcome to the wiki-only wiki!
```
IF NOT EXISTS(SELECT SettingKey FROM AdminSetting WHERE GroupName = 'Scene7' AND SettingKey = 'URLPath')
BEGIN
	INSERT INTO AdminSetting VALUES('Scene7','URLPath','http://images.shaneco.com/is/image/ShaneCo/',1,0,0,0,'')
END
ELSE BEGIN
	UPDATE AdminSetting SET SettingValue = 'http://images.shaneco.com/is/image/ShaneCo/', LoadOnWebStartup = 1, LoadOnEStoreSVCStartup = 0, LoadOnEStoreCatalogSVCStartup = 0, LoadOnEStoreUserSVCStartup = 0, Notes = '' WHERE GroupName = 'Scene7' AND SettingKey = 'URLPath'
END

IF NOT EXISTS(SELECT SettingKey FROM AdminSetting WHERE GroupName = 'Scene7' AND SettingKey = 'SecureURLPath')
BEGIN
	INSERT INTO AdminSetting VALUES('Scene7','SecureURLPath','https://a248.e.akamai.net/f/248/9086/10h/origin-d5.scene7.com/is/image/ShaneCo/',1,0,0,0,'')
END
ELSE BEGIN
	UPDATE AdminSetting SET SettingValue = 'https://a248.e.akamai.net/f/248/9086/10h/origin-d5.scene7.com/is/image/ShaneCo/', LoadOnWebStartup = 1, LoadOnEStoreSVCStartup = 0, LoadOnEStoreCatalogSVCStartup = 0, LoadOnEStoreUserSVCStartup = 0, Notes = '' WHERE GroupName = 'Scene7' AND SettingKey = 'SecureURLPath'
END


```
