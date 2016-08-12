Several registry values are read by DDAddin.

### General

If DDAddin 32bit is used under Windows 64bit, the keys under

    HKEY_LOCAL_MACHINE\SOFTWARE

have to be stored at

    HKEY_LOCAL_MACHINE\SOFTWARE\Wow6432Node



### License
The license key is stored as the default value of the following key:

    [HKEY_LOCAL_MACHINE\SOFTWARE\WILUTIONS\DnD to HTML5 Addin for Microsoft Outlook\License]
    @="your license"

### Maximum Files to Drag
This value defines, how many items can be dragged.

    [HKEY_LOCAL_MACHINE\SOFTWARE\WILUTIONS\DnD to HTML5 Addin for Microsoft Outlook]
    "MaxFiles"="-1"

or

    [HKEY_CURRENT_USER\SOFTWARE\WILUTIONS\DnD to HTML5 Addin for Microsoft Outlook]
    "MaxFiles"="-1"

Values:

    "1" : Only one item can be dragged (default before 1.0.5).
    "-1": no limit (default since 1.0.5).
    "0" : DDAddin does not transform drag-and-drop data.
    "<n>": n > 0, number of items that can be dragged.


### KeepTempFilesMinutes
The temporary files that are created for the dragged Outlook items are kept available for this number of minutes. The default value is 1440 minutes, which is the same as one day.

    [HKEY_LOCAL_MACHINE\SOFTWARE\WILUTIONS\DnD to HTML5 Addin for Microsoft Outlook]
    "KeepTempFilesMinutes"="1440"

or

    [HKEY_CURRENT_USER\SOFTWARE\WILUTIONS\DnD to HTML5 Addin for Microsoft Outlook]
    "KeepTempFilesMinutes"="1440"



### Logging
When looking for problems, a log file can be written that reports helpful program execution and state information.

    [HKEY_CURRENT_USER\Software\WILUTIONS\DnD to HTML5 Addin for Microsoft Outlook]
    "LogLevel"="debug"
    "LogAppend"="false"
    "LogFile"="d:\\temp\\log\\ddaddin.log"


### Target Effect
If Outlook item (e.g. mail) is dragged into another application, ignore the drop effect (COPY or MOVE) 
returned from this application.
Default value is true: Outlook receives always the COPY effect which keeps the item 
where it is and does not move it to the folder of deleted items.

    [HKEY_LOCAL_MACHINE\Software\WILUTIONS\DnD to HTML5 Addin for Microsoft Outlook]
    IgnoreTargetEffectIfDroppedIntoOtherApplication="true"

or

    [HKEY_CURRENT_USER\Software\WILUTIONS\DnD to HTML5 Addin for Microsoft Outlook]
    IgnoreTargetEffectIfDroppedIntoOtherApplication="true"



