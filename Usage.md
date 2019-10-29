# How to use KPSimpleBackup

## Content
[Initial Setup](#initial-setup)  
[General Settings](#general-settings)  
[Advanced Settings](#advanced-settings)  
[Network Shares / Samba / etc]()  

## Initial Setup
To enable Backups simply go to `Tools -> KPSimpleBackup -> Settings` and add at least one folder where the backup files should be stored.

## General Settings
![general-settings-screenshot](https://raw.githubusercontent.com/marvinweber/KPSimpleBackup/master/resources/screenshots/settings_general.png)
1. **Amount of backup-files** (latest ones of course) to keep per database.
2. **Add new backup location** / path. A backup will be created in every directory listed here.
3. **Remove the selected backup location**.
4. **Date/ time format** to use for the backup files.  
:warning: Currently backup-files will be deleted depending on their lexicographical order, i.e. you should avoid using a format where the lexicographical order does not match the "time-of-save" order.  
Only the following characters are allowed: `:._+-;` (additionally to the "configuration"-characters)  
More information about the format in [this Microsoft documentation](https://docs.microsoft.com/en-us/dotnet/standard/base-types/standard-date-and-time-format-strings).

## Advanced Settings
![general-settings-screenshot](https://raw.githubusercontent.com/marvinweber/KPSimpleBackup/master/resources/screenshots/settings_advanced.png)
~ WIP ~