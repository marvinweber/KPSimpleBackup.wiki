# How to use KPSimpleBackup

## Content
[Initial Setup](#initial-setup)  
[General Settings](#general-settings)  
[Advanced Settings](#advanced-settings)  
[Network Shares / Samba / etc]()  

## Initial Setup
To enable Backups simply go to `Tools -> KPSimpleBackup -> Settings` and add at least one folder where the backup files should be stored.

## Settings
General Settings           |  Advanced Settings
:-------------------------:|:-------------------------:
![general-settings-screenshot](https://raw.githubusercontent.com/marvinweber/KPSimpleBackup/master/resources/screenshots/settings_general.png)  |  ![general-settings-screenshot](https://raw.githubusercontent.com/marvinweber/KPSimpleBackup/master/resources/screenshots/settings_advanced.png)

## General Settings

1. **Amount of backup-files** (latest ones of course) to keep per database.  
2. **Add new backup location** / path. A backup will be created in every directory listed here.  
3. **Remove the selected backup location**.  
4. **Date/ time format** to use for the backup files.  
:warning: Currently backup-files will be deleted depending on their lexicographical order, i.e. you should avoid using a format where the lexicographical order does not match the "time-of-save" order.  
Only the following characters are allowed: `:._+-;` (additionally to the "configuration"-characters)  
More information about the format in [this Microsoft documentation](https://docs.microsoft.com/en-us/dotnet/standard/base-types/standard-date-and-time-format-strings).  
## Advanced Settings
5. You can either use the file-name of the KeePass-file (**Default and recommended**) or the _name_ of your database for the backup-file names.
6. Deleted backup files (by cleanup) will be moved to your recycle bin by default. If you wish to delete them permanentley directly, disable this option. (⚠️ Please test, whether cleanup is working properly, before you disable this feature!)
7. Disable this feature, if you only want to backup your database manually (via the plugin context menu). Otherwise, a backup will be created everytime the database is being saved.
8. By default backup-files will be created with the same file-extension (ending) as the original "backed-up" database-file. You can set a custom file ending here, that should be used for backup files.


~ WIP ~