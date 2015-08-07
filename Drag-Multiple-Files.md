Dragging multiple items is disabled by default. This is because DDAddin has to create temporary files when you start drag. Creating temporary files for many selected items might take some seconds and can disturb the operation. 

You can enable dragging any number of files by setting this registry key:

    Windows Registry Editor Version 5.00

    [HKEY_CURRENT_USER\Software\WILUTIONS\DnD to HTML5 Addin for Microsoft Outlook]
    "maxFiles"="-1"


In order activate this option for all users of the computer, set the "maxFiles" value in the related `HKEY_LOCAL_MACHINE` branch as described below:
For 32bit Outlook on 64bit Windows:

    [HKEY_LOCAL_MACHINE\SOFTWARE\Wow6432Node\WILUTIONS\DnD to HTML5 Addin for Microsoft Outlook]
    "maxFiles"="-1"

For others:

    [HKEY_LOCAL_MACHINE\SOFTWARE\WILUTIONS\DnD to HTML5 Addin for Microsoft Outlook]
    "maxFiles"="-1"


